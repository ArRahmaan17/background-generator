<script>
  import chroma from "chroma-js";

  const DEFAULT_ANGLE = 135;
  const HUE_OFFSET = 25;

  const presets = {
    soft: { label: "Soft", s: [40, 70], l: [40, 70] },
    vibrant: { label: "Vibrant", s: [70, 95], l: [42, 65] },
    pastel: { label: "Pastel", s: [35, 70], l: [82, 94] },
    dark: { label: "Dark", s: [30, 80], l: [10, 22] },
  };

  function clamp(n, min, max) {
    return Math.min(max, Math.max(min, n));
  }

  function normalizeHue(h) {
    let v = h % 360;
    if (v < 0) v += 360;
    return v;
  }

  function randInt(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
  }

  function randFloat(min, max) {
    return Math.random() * (max - min) + min;
  }

  function toSafeHex(value) {
    try {
      return chroma(value).hex().toLowerCase();
    } catch {
      return null;
    }
  }

  function generateSmartColors(baseHue, presetKey = "soft") {
    const preset = presets[presetKey] ?? presets.soft;
    const saturation = randFloat(preset.s[0], preset.s[1]);
    const lightness = randFloat(preset.l[0], preset.l[1]);

    const hues = [
      normalizeHue(baseHue),
      normalizeHue(baseHue + HUE_OFFSET),
      normalizeHue(baseHue - HUE_OFFSET),
    ];

    // Add a little depth without leaving the readability-friendly ranges.
    const lightnessJitter = [0, randFloat(-7, 7), randFloat(-10, 10)];
    const saturationJitter = [0, randFloat(-6, 6), randFloat(-8, 8)];

    return hues.map((h, i) => {
      const s = clamp(saturation + saturationJitter[i], 0, 100);
      const l = clamp(lightness + lightnessJitter[i], 0, 100);
      return chroma
        .hsl(h, s / 100, l / 100)
        .hex()
        .toLowerCase();
    });
  }

  function makeLinearGradient(angle, colors, stops) {
    const usedStops =
      stops?.length === colors.length
        ? stops
        : colors.map((_, i) => (i / (colors.length - 1)) * 100);
    const parts = colors.map(
      (c, i) => `${c} ${clamp(usedStops[i], 0, 100).toFixed(0)}%`,
    );
    return `linear-gradient(${angle}deg, ${parts.join(", ")})`;
  }

  function makeMeshGradient(colors, points, stop = 70) {
    const usedPoints =
      points?.length === colors.length
        ? points
        : [
            { x: 20, y: 30 },
            { x: 80, y: 70 },
            { x: 50, y: 50 },
          ];
    const layers = colors.map((c, i) => {
      const p = usedPoints[i];
      const x = clamp(p.x, 0, 100).toFixed(0);
      const y = clamp(p.y, 0, 100).toFixed(0);
      return `radial-gradient(at ${x}% ${y}%, ${c} 0%, transparent ${clamp(
        stop,
        55,
        85,
      ).toFixed(0)}%)`;
    });
    return layers.join(", ");
  }

  function compressForTailwind(value) {
    // Tailwind arbitrary values dislike spaces; underscores are accepted as spaces.
    return value.replace(/\s+/g, "_");
  }

  async function copyText(text) {
    try {
      await navigator.clipboard.writeText(text);
      return true;
    } catch {
      try {
        const el = document.createElement("textarea");
        el.value = text;
        el.setAttribute("readonly", "");
        el.style.position = "fixed";
        el.style.left = "-9999px";
        document.body.appendChild(el);
        el.select();
        const ok = document.execCommand("copy");
        document.body.removeChild(el);
        return ok;
      } catch {
        return false;
      }
    }
  }

  function downloadText(filename, text) {
    const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 0);
  }

  function encodeState(state) {
    const payload = {
      m: state.mode,
      a: Math.round(state.angle),
      h: Math.round(state.baseHue),
      p: state.preset,
      v: state.previewLayout,
      c: state.colors,
      s: state.stops,
      g: state.meshPoints,
    };
    return btoa(unescape(encodeURIComponent(JSON.stringify(payload))));
  }

  function decodeState(encoded) {
    try {
      const json = decodeURIComponent(escape(atob(encoded)));
      const payload = JSON.parse(json);
      if (!payload || typeof payload !== "object") return null;
      return payload;
    } catch {
      return null;
    }
  }

  let mode = "linear"; // 'linear' | 'mesh'
  let angle = DEFAULT_ANGLE;
  let baseHue = randInt(0, 359);
  let preset = "soft";
  let previewLayout = "split"; // 'split' | 'light' | 'dark'
  let controlsOpen = false;
  let ctaCollapsed = false;

  let colors = generateSmartColors(baseHue, preset);
  let stops = [0, 50, 100];
  let meshPoints = [
    { x: 20, y: 30 },
    { x: 80, y: 70 },
    { x: 50, y: 50 },
  ];
  let meshStop = 70;

  let toast = null;
  let toastTimer = null;

  function showToast(message) {
    toast = message;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => (toast = null), 1600);
  }

  $: if (typeof document !== "undefined") {
    document.documentElement.style.overflow = controlsOpen ? "hidden" : "";
  }

  // Cross-fade background updates (gradients don't transition reliably).
  let bgA = "";
  let bgB = "";
  let showA = true;

  $: gradientValue =
    mode === "mesh"
      ? makeMeshGradient(colors, meshPoints, meshStop)
      : makeLinearGradient(angle, colors, stops);

  $: cssOutput = `background: ${gradientValue};`;
  $: tailwindOutput = `bg-[${compressForTailwind(gradientValue)}]`;

  function tweakTextColor(hex, theme) {
    const [h, s, l] = chroma(hex).hsl();
    if (!Number.isFinite(h) || !Number.isFinite(s) || !Number.isFinite(l))
      return hex;

    if (theme === "dark") {
      const nextL = clamp(l + 0.22, 0.58, 0.9);
      const nextS = clamp(s + 0.05, 0, 1);
      return chroma.hsl(h, nextS, nextL).hex().toLowerCase();
    }

    // light theme: push text darker so it stays readable in light UI chrome
    const nextL = clamp(l - 0.22, 0.12, 0.52);
    const nextS = clamp(s + 0.03, 0, 1);
    return chroma.hsl(h, nextS, nextL).hex().toLowerCase();
  }

  $: headlineColorsDark = colors.map((c) => tweakTextColor(c, "dark"));
  $: headlineColorsLight = colors
    .map((c) => tweakTextColor(c, "light"))
    .reverse();
  $: headlineGradientDark = makeLinearGradient(
    angle,
    headlineColorsDark,
    stops,
  );
  $: headlineGradientLight = makeLinearGradient(
    angle,
    headlineColorsLight,
    stops,
  );

  function applyBackground(value) {
    if (showA) bgB = value;
    else bgA = value;
    showA = !showA;
  }

  $: applyBackground(gradientValue);

  function regenerate({ randomizeHue = true } = {}) {
    if (randomizeHue) baseHue = randInt(0, 359);
    colors = generateSmartColors(baseHue, preset);
    stops = [0, 50, 100];
    meshPoints = [
      { x: randInt(10, 35), y: randInt(15, 45) },
      { x: randInt(65, 90), y: randInt(55, 85) },
      { x: randInt(35, 65), y: randInt(30, 70) },
    ];
  }

  function setColorAt(index, value) {
    const hex = toSafeHex(value);
    if (!hex) return;
    colors = colors.map((c, i) => (i === index ? hex : c));
  }

  function setStopAt(index, value) {
    const v = clamp(Number(value), 0, 100);
    stops = stops.map((s, i) => (i === index ? v : s));
  }

  function setPointAt(index, axis, value) {
    const v = clamp(Number(value), 0, 100);
    meshPoints = meshPoints.map((p, i) =>
      i === index ? { ...p, [axis]: v } : p,
    );
  }

  function ensureFromUrl() {
    const hash = window.location.hash?.slice(1);
    if (!hash) return;
    const decoded = decodeState(hash);
    if (!decoded) return;

    mode = decoded.m === "mesh" ? "mesh" : "linear";
    angle = clamp(Number(decoded.a ?? DEFAULT_ANGLE), 0, 360);
    baseHue = clamp(Number(decoded.h ?? baseHue), 0, 359);
    preset = presets[decoded.p] ? decoded.p : preset;

    if (Array.isArray(decoded.c) && decoded.c.length === 3) {
      const next = decoded.c.map((c) => toSafeHex(c)).filter(Boolean);
      if (next.length === 3) colors = next;
    }
    if (Array.isArray(decoded.s) && decoded.s.length === 3) {
      stops = decoded.s.map((n, i) =>
        typeof n === "number" ? clamp(n, 0, 100) : stops[i],
      );
    }
    if (Array.isArray(decoded.g) && decoded.g.length === 3) {
      meshPoints = decoded.g.map((p, i) => ({
        x: clamp(Number(p?.x ?? meshPoints[i].x), 0, 100),
        y: clamp(Number(p?.y ?? meshPoints[i].y), 0, 100),
      }));
    }

    if (
      decoded?.v === "light" ||
      decoded?.v === "dark" ||
      decoded?.v === "split"
    ) {
      previewLayout = decoded.v;
    }
  }

  let readyForUrlSync = false;
  if (typeof window !== "undefined") {
    ensureFromUrl();
    readyForUrlSync = true;
  }

  function syncUrl() {
    const encoded = encodeState({
      mode,
      angle,
      baseHue,
      preset,
      colors,
      stops,
      meshPoints,
      previewLayout,
    });
    const next = `#${encoded}`;
    if (window.location.hash !== next)
      window.history.replaceState(null, "", next);
  }

  $: if (readyForUrlSync) syncUrl();
</script>

<main class="app">
  <header class="topbar">
    <div class="brand">
      <div class="logo" aria-hidden="true"></div>
      <div class="title">
        <div class="name">MakeGradients</div>
        <div class="tag">Make Your Own Elegant Background</div>
      </div>
    </div>
    <div class="actions">
      <button
        class="btn ghost"
        on:click={async () => {
          const ok = await copyText(window.location.href);
          showToast(ok ? "Share link copied" : "Copy failed");
        }}
      >
        Share
      </button>
      <button
        class="btn"
        on:click={() => {
          downloadText(
            "background.txt",
            `/* Raw CSS */\n${cssOutput}\n\n/* Tailwind */\n${tailwindOutput}\n`,
          );
          showToast("Exported background.txt");
        }}
      >
        Export
      </button>
    </div>
  </header>

  <section class="layout">
    <section class={`preview ${ctaCollapsed ? "cta-collapsed" : ""}`}>
      <div
        class={`mobile-cta ${ctaCollapsed ? "collapsed" : ""}`}
        aria-label="Quick actions"
      >
        <div class="cta-head">
          <div class="cta-title">Generate your's</div>
          <div class="cta-head-actions">
            <button
              class="btn tiny primary"
              on:click={() => {
                regenerate({ randomizeHue: true });
                showToast("Generated");
              }}
            >
              Generate
            </button>
            <button
              class="btn tiny"
              aria-expanded={!ctaCollapsed}
              aria-controls="mobile-cta-body"
              on:click={() => (ctaCollapsed = !ctaCollapsed)}
            >
              {ctaCollapsed ? "Expand" : "Collapse"}
            </button>
          </div>
        </div>

        <div class="cta-body" id="mobile-cta-body">
          <div class="cta-sub">
            Preview it in light + dark UI before you ship.
          </div>
          <div class="cta-actions">
            <button class="btn tiny" on:click={() => (controlsOpen = true)}>
              Edit controls
            </button>
          </div>
        </div>
      </div>

      <div class="preview-grid">
        {#if previewLayout === "split" || previewLayout === "dark"}
          <div class="preview-frame theme-dark" aria-label="Dark preview">
            <div class="bg-stack">
              <div
                class="bg layer"
                style={`background:${bgA}; opacity:${showA ? 1 : 0};`}
              ></div>
              <div
                class="bg layer"
                style={`background:${bgB}; opacity:${showA ? 0 : 1};`}
              ></div>
              <div class="grain" aria-hidden="true"></div>
            </div>

            <div class="preview-content">
              <div class="chip">Dark UI Preview</div>
              <div class="hero">
                <h1
                  class="headline"
                  style={`background-image:${headlineGradientDark};`}
                >
                  Keep the portfolio sharp.
                </h1>
                <p class="sub">
                  Monitor the state of your UI at a glance. Generate gradients
                  that stay readable on dark surfaces.
                </p>
              </div>

              <div class="cards">
                <div class="glass card">
                  <div class="card-title">Typography Preview</div>
                  <p class="card-body">
                    The H1 uses a slightly “flipped” lightness configuration so
                    it remains readable even when the palette is soft.
                  </p>
                  <div class="pill-row">
                    <span class="pill">Button</span>
                    <span class="pill">Tag</span>
                    <span class="pill">Badge</span>
                  </div>
                </div>

                <div class="glass meta">
                  <div class="kv">
                    <div class="k">Mode</div>
                    <div class="v">
                      {mode === "mesh" ? "Mesh illusion" : "Linear"}
                    </div>
                  </div>
                  <div class="kv">
                    <div class="k">Angle</div>
                    <div class="v">{Math.round(angle)}°</div>
                  </div>
                  <div class="kv">
                    <div class="k">Preset</div>
                    <div class="v">{presets[preset]?.label}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        {/if}

        {#if previewLayout === "split" || previewLayout === "light"}
          <div class="preview-frame theme-light" aria-label="Light preview">
            <div class="bg-stack">
              <div
                class="bg layer"
                style={`background:${bgA}; opacity:${showA ? 1 : 0};`}
              ></div>
              <div
                class="bg layer"
                style={`background:${bgB}; opacity:${showA ? 0 : 1};`}
              ></div>
              <div class="grain light" aria-hidden="true"></div>
            </div>

            <div class="preview-content">
              <div class="chip light">Light UI Preview</div>
              <div class="hero">
                <h1
                  class="headline light"
                  style={`background-image:${headlineGradientLight};`}
                >
                  Keep the portfolio sharp.
                </h1>
                <p class="sub light">
                  Same background, but shown through light UI chrome. The H1
                  gradient flips darker for readability.
                </p>
              </div>

              <div class="cards">
                <div class="glass light card">
                  <div class="card-title light">Typography Preview</div>
                  <p class="card-body light">
                    Check contrast on light cards too. If the palette is bright,
                    the headline uses a darker gradient variant.
                  </p>
                  <div class="pill-row">
                    <span class="pill light">Button</span>
                    <span class="pill light">Tag</span>
                    <span class="pill light">Badge</span>
                  </div>
                </div>

                <div class="glass light meta">
                  <div class="kv">
                    <div class="k light">Mode</div>
                    <div class="v light">
                      {mode === "mesh" ? "Mesh illusion" : "Linear"}
                    </div>
                  </div>
                  <div class="kv">
                    <div class="k light">Angle</div>
                    <div class="v light">{Math.round(angle)}°</div>
                  </div>
                  <div class="kv">
                    <div class="k light">Preset</div>
                    <div class="v light">{presets[preset]?.label}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        {/if}
      </div>

      <div class="mobile-output" aria-label="Output">
        <div class="mobile-output-head">
          <div class="mobile-output-title">Output</div>
          <button class="btn tiny" on:click={() => (controlsOpen = true)}
            >More</button
          >
        </div>
        <div class="mobile-output-grid">
          <button
            class="btn tiny"
            on:click={async () => {
              const ok = await copyText(cssOutput);
              showToast(ok ? "CSS copied" : "Copy failed");
            }}
          >
            Copy CSS
          </button>
          <button
            class="btn tiny"
            on:click={async () => {
              const ok = await copyText(tailwindOutput);
              showToast(ok ? "Tailwind copied" : "Copy failed");
            }}
          >
            Copy Tailwind
          </button>
        </div>
        <pre class="mobile-code">{cssOutput}</pre>
        <pre class="mobile-code">{tailwindOutput}</pre>
      </div>
    </section>

    {#if controlsOpen}
      <button
        class="backdrop"
        aria-label="Close controls"
        on:click={() => (controlsOpen = false)}
      ></button>
    {/if}

    <aside
      class={`panel ${controlsOpen ? "open" : ""}`}
      aria-label="Controls panel"
    >
      <div class="panel-head">
        <div class="panel-title">Controls</div>
        <div class="panel-sub">3 stops color palette</div>
        <button
          class="btn tiny close-btn"
          on:click={() => (controlsOpen = false)}>Close</button
        >
      </div>

      <div class="row">
        <button
          class="btn primary"
          on:click={() => regenerate({ randomizeHue: true })}>Generate</button
        >
        <button class="btn" on:click={() => regenerate({ randomizeHue: false })}
          >Refresh palette</button
        >
      </div>

      <div class="grid">
        <label class="field">
          <span class="label">Mode</span>
          <select bind:value={mode}>
            <option value="linear">Linear (135° rule)</option>
            <option value="mesh">Mesh illusion</option>
          </select>
        </label>

        <label class="field">
          <span class="label">Preset</span>
          <select
            bind:value={preset}
            on:change={() => (colors = generateSmartColors(baseHue, preset))}
          >
            {#each Object.entries(presets) as [k, v]}
              <option value={k}>{v.label}</option>
            {/each}
          </select>
        </label>
      </div>

      <label class="field">
        <span class="label">Preview</span>
        <select bind:value={previewLayout}>
          <option value="split">Light + Dark</option>
          <option value="light">Light only</option>
          <option value="dark">Dark only</option>
        </select>
      </label>

      <label class="field">
        <span class="label">Base Hue</span>
        <div class="range">
          <input
            type="range"
            min="0"
            max="359"
            bind:value={baseHue}
            on:input={() => (colors = generateSmartColors(baseHue, preset))}
          />
          <span class="mono">{Math.round(baseHue)}</span>
        </div>
      </label>

      <label class="field">
        <span class="label">Angle</span>
        <div class="range">
          <input type="range" min="0" max="360" bind:value={angle} />
          <span class="mono">{Math.round(angle)}°</span>
        </div>
      </label>

      <div class="divider"></div>

      <div class="section-title">Color Stops</div>
      <div class="stops">
        {#each colors as c, i (i)}
          <div class="stop">
            <div class="swatch" style={`background:${c};`}></div>
            <div class="stop-controls">
              <div class="stop-row">
                <input
                  class="hex"
                  value={c}
                  on:change={(e) => setColorAt(i, e.currentTarget.value)}
                  aria-label={`Color ${i + 1}`}
                />
                <input
                  type="color"
                  value={c}
                  on:input={(e) => setColorAt(i, e.currentTarget.value)}
                  aria-label={`Pick color ${i + 1}`}
                />
              </div>

              <div class="stop-row">
                <span class="mini">Stop</span>
                <input
                  class="num"
                  type="number"
                  min="0"
                  max="100"
                  value={stops[i]}
                  on:change={(e) => setStopAt(i, e.currentTarget.value)}
                  disabled={mode === "mesh"}
                />
                <span class="mini">%</span>
              </div>

              {#if mode === "mesh"}
                <div class="stop-row">
                  <span class="mini">X</span>
                  <input
                    class="num"
                    type="number"
                    min="0"
                    max="100"
                    value={meshPoints[i].x}
                    on:change={(e) => setPointAt(i, "x", e.currentTarget.value)}
                  />
                  <span class="mini">Y</span>
                  <input
                    class="num"
                    type="number"
                    min="0"
                    max="100"
                    value={meshPoints[i].y}
                    on:change={(e) => setPointAt(i, "y", e.currentTarget.value)}
                  />
                </div>
              {/if}
            </div>
          </div>
        {/each}
      </div>

      {#if mode === "mesh"}
        <label class="field">
          <span class="label">Mesh Smoothness</span>
          <div class="range">
            <input type="range" min="55" max="85" bind:value={meshStop} />
            <span class="mono">{Math.round(meshStop)}%</span>
          </div>
        </label>
      {/if}

      <div class="desktop-output">
        <div class="divider"></div>
        <div class="section-title">Output</div>

        <div class="output">
          <div class="out-row">
            <div class="out-label">Raw CSS</div>
            <button
              class="btn tiny"
              on:click={async () => {
                const ok = await copyText(cssOutput);
                showToast(ok ? "CSS copied" : "Copy failed");
              }}
            >
              Copy
            </button>
          </div>
          <pre class="code">{cssOutput}</pre>
        </div>

        <div class="output">
          <div class="out-row">
            <div class="out-label">Tailwind</div>
            <button
              class="btn tiny"
              on:click={async () => {
                const ok = await copyText(tailwindOutput);
                showToast(ok ? "Tailwind copied" : "Copy failed");
              }}
            >
              Copy
            </button>
          </div>
          <pre class="code">{tailwindOutput}</pre>
        </div>
      </div>
    </aside>
  </section>

  {#if toast}
    <div class="toast" role="status" aria-live="polite">{toast}</div>
  {/if}
</main>

<svelte:window
  on:keydown={(e) => e.key === "Escape" && (controlsOpen = false)}
/>

<style>
  .app {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 18px;
    position: sticky;
    top: 0;
    z-index: 5;
    background: rgba(10, 12, 18, 0.78);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;
  }

  .logo {
    width: 34px;
    height: 34px;
    border-radius: 12px;
    background: linear-gradient(
      135deg,
      rgba(255, 255, 255, 0.16),
      rgba(255, 255, 255, 0.02)
    );
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
    position: relative;
    overflow: hidden;
  }

  .logo::after {
    content: "";
    position: absolute;
    inset: -40%;
    background: radial-gradient(
      circle at 30% 30%,
      rgba(255, 255, 255, 0.35),
      transparent 58%
    );
    transform: rotate(25deg);
  }

  .title {
    min-width: 0;
  }

  .name {
    font-weight: 700;
    letter-spacing: 0.2px;
    line-height: 1.1;
  }

  .tag {
    font-size: 12px;
    color: var(--muted);
    margin-top: 3px;
  }

  .actions {
    display: flex;
    gap: 10px;
  }

  .mobile-only {
    display: none;
  }

  .layout {
    flex: 1;
    display: grid;
    grid-template-columns: 1fr 420px;
    gap: 14px;
    padding: 14px;
  }

  @media (max-width: 980px) {
    .layout {
      grid-template-columns: 1fr;
    }

    .mobile-only {
      display: inline-flex;
    }
  }

  .preview {
    min-height: 520px;
    position: relative;
  }

  .mobile-cta {
    display: none;
    position: absolute;
    top: 12px;
    left: 12px;
    right: 12px;
    z-index: 4;
    padding: 12px 12px 11px;
    border-radius: 16px;
    background: rgba(15, 15, 22, 0.42);
    border: 1px solid rgba(255, 255, 255, 0.14);
    backdrop-filter: blur(14px);
    box-shadow: 0 18px 55px rgba(0, 0, 0, 0.25);
  }

  .cta-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .cta-head-actions {
    display: flex;
    gap: 10px;
    align-items: center;
    flex: 0 0 auto;
  }

  .cta-title {
    font-weight: 800;
    letter-spacing: 0.1px;
  }

  .cta-body {
    overflow: hidden;
    max-height: 120px;
    opacity: 1;
    transition: max-height 180ms ease, opacity 180ms ease;
  }

  .mobile-cta.collapsed .cta-body {
    max-height: 0;
    opacity: 0;
  }

  .cta-sub {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.76);
    line-height: 1.35;
    margin-top: 8px;
  }

  .cta-actions {
    display: flex;
    gap: 10px;
    margin-top: 10px;
  }

  .mobile-output {
    display: none;
    margin-top: 14px;
    padding: 12px;
    border-radius: 16px;
    background: rgba(15, 15, 22, 0.42);
    border: 1px solid rgba(255, 255, 255, 0.14);
    backdrop-filter: blur(14px);
    box-shadow: 0 18px 55px rgba(0, 0, 0, 0.18);
  }

  .mobile-output-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 10px;
  }

  .mobile-output-title {
    font-weight: 800;
    letter-spacing: 0.1px;
  }

  .mobile-output-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 10px;
  }

  .mobile-code {
    margin: 0;
    padding: 10px;
    border-radius: 14px;
    background: rgba(0, 0, 0, 0.18);
    border: 1px solid rgba(255, 255, 255, 0.1);
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      "Liberation Mono", "Courier New", monospace;
    font-size: 12px;
    white-space: pre-wrap;
    word-break: break-word;
    color: rgba(255, 255, 255, 0.88);
  }

  .preview-grid {
    height: 100%;
    display: grid;
    grid-template-columns: 1fr;
    gap: 14px;
  }

  @media (min-width: 1040px) {
    .preview-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  .preview-frame {
    position: relative;
    border-radius: var(--radius);
    overflow: hidden;
    box-shadow: var(--shadow);
    min-height: 520px;
  }

  @media (max-width: 980px) {
    .mobile-cta {
      display: block;
    }

    .mobile-output {
      display: block;
    }

    .preview-frame {
      min-height: 560px;
    }

    .preview-content {
      padding-top: clamp(86px, 18vw, 120px);
    }

    .preview.cta-collapsed .preview-content {
      padding-top: clamp(64px, 14vw, 96px);
    }
  }

  .bg-stack {
    position: absolute;
    inset: 0;
  }

  .bg.layer {
    position: absolute;
    inset: 0;
    transition: opacity 520ms ease;
  }

  .grain {
    position: absolute;
    inset: 0;
    pointer-events: none;
    opacity: 0.14;
    mix-blend-mode: overlay;
    background-image: radial-gradient(
        circle at 20% 10%,
        rgba(255, 255, 255, 0.18),
        transparent 48%
      ),
      radial-gradient(circle at 80% 90%, rgba(0, 0, 0, 0.2), transparent 52%),
      repeating-linear-gradient(
        0deg,
        rgba(255, 255, 255, 0.07) 0 1px,
        transparent 1px 2px
      );
    filter: blur(0.2px);
  }

  .grain.light {
    opacity: 0.1;
    mix-blend-mode: soft-light;
  }

  .preview-content {
    position: relative;
    z-index: 2;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: clamp(22px, 4vw, 54px);
    gap: 22px;
  }

  .chip {
    align-self: flex-start;
    padding: 7px 10px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 700;
    background: rgba(0, 0, 0, 0.22);
    border: 1px solid rgba(255, 255, 255, 0.14);
    backdrop-filter: blur(10px);
  }

  .chip.light {
    background: rgba(255, 255, 255, 0.62);
    border-color: rgba(0, 0, 0, 0.12);
    color: rgba(16, 18, 26, 0.92);
  }

  .hero {
    max-width: 760px;
  }

  .headline {
    margin: 0;
    font-size: clamp(34px, 4.6vw, 62px);
    font-weight: 800;
    letter-spacing: -0.02em;
    line-height: 1.02;
    background-size: 160% 160%;
    color: transparent;
    -webkit-background-clip: text;
    background-clip: text;
    text-shadow: 0 14px 40px rgba(0, 0, 0, 0.35);
  }

  .headline.light {
    text-shadow: 0 14px 40px rgba(255, 255, 255, 0.25);
  }

  .sub {
    margin: 14px 0 0;
    font-size: 15px;
    color: rgba(255, 255, 255, 0.9);
    line-height: 1.6;
    max-width: 60ch;
  }

  .sub.light {
    color: rgba(16, 18, 26, 0.82);
    text-shadow: 0 10px 30px rgba(255, 255, 255, 0.35);
  }

  .cards {
    display: grid;
    grid-template-columns: 1fr 260px;
    gap: 14px;
    align-items: end;
  }

  @media (max-width: 980px) {
    .cards {
      display: flex;
      flex-wrap: wrap;
      align-items: stretch;
    }

    .cards .card {
      flex: 1 1 420px;
    }

    .cards .meta {
      flex: 1 1 260px;
    }
  }

  .glass {
    background: rgba(15, 15, 22, 0.35);
    border: 1px solid rgba(255, 255, 255, 0.14);
    backdrop-filter: blur(14px);
    border-radius: var(--radius);
  }

  .glass.light {
    background: rgba(255, 255, 255, 0.62);
    border-color: rgba(0, 0, 0, 0.12);
    color: rgba(16, 18, 26, 0.92);
  }

  .card {
    padding: 16px 16px 14px;
  }

  .card-title {
    font-weight: 700;
    font-size: 13px;
    letter-spacing: 0.02em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.92);
  }

  .card-title.light {
    color: rgba(16, 18, 26, 0.86);
  }

  .card-body {
    margin: 10px 0 12px;
    color: rgba(255, 255, 255, 0.86);
    line-height: 1.55;
    font-size: 13px;
  }

  .card-body.light {
    color: rgba(16, 18, 26, 0.8);
  }

  .pill-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }

  .pill {
    padding: 6px 10px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.12);
    font-size: 12px;
    color: rgba(255, 255, 255, 0.88);
  }

  .pill.light {
    background: rgba(0, 0, 0, 0.06);
    border-color: rgba(0, 0, 0, 0.1);
    color: rgba(16, 18, 26, 0.82);
  }

  .meta {
    padding: 14px;
    display: grid;
    gap: 10px;
  }

  .kv {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .k {
    color: rgba(255, 255, 255, 0.76);
    font-size: 12px;
  }

  .v {
    font-weight: 700;
    font-size: 12px;
  }

  .k.light {
    color: rgba(16, 18, 26, 0.64);
  }

  .v.light {
    color: rgba(16, 18, 26, 0.9);
  }

  .panel {
    border-radius: var(--radius);
    overflow: hidden;
    background: var(--panel);
    border: 1px solid var(--panel-border);
    backdrop-filter: blur(16px);
    box-shadow: var(--shadow);
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    min-height: 520px;
  }

  .panel-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 4px;
    position: relative;
  }

  .close-btn {
    display: none;
    margin-left: auto;
  }

  .panel-title {
    font-weight: 800;
    letter-spacing: 0.2px;
  }

  .panel-sub {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.7);
    text-align: right;
  }

  .backdrop {
    display: none;
  }

  @media (max-width: 980px) {
    .panel {
      position: fixed;
      left: 12px;
      right: 12px;
      bottom: 12px;
      max-height: calc(100vh - 24px);
      min-height: auto;
      height: auto;
      overflow: auto;
      z-index: 20;
      transform: translateY(calc(100% + 24px));
      transition: transform 220ms ease;
      border-radius: 22px;
      padding-bottom: 18px;
    }

    .panel.open {
      transform: translateY(0);
    }

    .close-btn {
      display: inline-flex;
    }

    .panel-sub {
      display: none;
    }

    .desktop-output {
      display: none;
    }

    .backdrop {
      display: block;
      position: fixed;
      inset: 0;
      z-index: 19;
      border: 0;
      background: rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(2px);
      padding: 0;
    }
  }

  .row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .btn {
    appearance: none;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.06);
    color: rgba(255, 255, 255, 0.92);
    border-radius: 12px;
    padding: 10px 12px;
    cursor: pointer;
    transition:
      transform 120ms ease,
      background 120ms ease,
      border-color 120ms ease;
    user-select: none;
  }

  .btn:hover {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
  }

  .btn:active {
    transform: translateY(1px);
  }

  .btn.primary {
    border-color: rgba(255, 255, 255, 0.2);
    background: rgba(255, 255, 255, 0.14);
  }

  .btn.ghost {
    background: transparent;
  }

  .btn.tiny {
    padding: 7px 10px;
    border-radius: 10px;
    font-size: 12px;
  }

  .field {
    display: grid;
    gap: 6px;
  }

  .label {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.74);
  }

  select,
  input[type="number"],
  input[type="text"] {
    width: 100%;
    background: rgba(0, 0, 0, 0.26);
    border: 1px solid rgba(255, 255, 255, 0.14);
    color: rgba(255, 255, 255, 0.92);
    border-radius: 12px;
    padding: 10px 10px;
    outline: none;
  }

  input[type="range"] {
    width: 100%;
  }

  .range {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 10px;
    align-items: center;
  }

  .mono {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      "Liberation Mono", "Courier New", monospace;
    font-size: 12px;
    color: rgba(255, 255, 255, 0.82);
    min-width: 52px;
    text-align: right;
  }

  .divider {
    height: 1px;
    background: rgba(255, 255, 255, 0.1);
    margin: 6px 0;
  }

  .section-title {
    font-weight: 700;
    font-size: 12px;
    letter-spacing: 0.02em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.76);
  }

  .stops {
    display: grid;
    gap: 10px;
  }

  .stop {
    display: grid;
    grid-template-columns: 32px 1fr;
    gap: 10px;
    padding: 10px;
    border-radius: 14px;
    background: rgba(0, 0, 0, 0.18);
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .swatch {
    width: 32px;
    height: 32px;
    border-radius: 10px;
    border: 1px solid rgba(255, 255, 255, 0.16);
  }

  .stop-controls {
    display: grid;
    gap: 8px;
  }

  .stop-row {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 8px;
    align-items: center;
  }

  .stop-row + .stop-row {
    margin-top: -2px;
  }

  .hex {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      "Liberation Mono", "Courier New", monospace;
    padding: 9px 10px;
  }

  input[type="color"] {
    width: 44px;
    height: 38px;
    padding: 0;
    border-radius: 12px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.26);
    cursor: pointer;
  }

  .mini {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.72);
    padding: 0 4px;
  }

  .num {
    width: 100%;
    padding: 8px 8px;
  }

  .output {
    margin-top: 10px;
    border-radius: 14px;
    background: rgba(0, 0, 0, 0.18);
    border: 1px solid rgba(255, 255, 255, 0.1);
    overflow: hidden;
  }

  .out-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 10px 8px;
    gap: 10px;
  }

  .out-label {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.82);
    font-weight: 700;
  }

  .code {
    margin: 0;
    padding: 10px;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      "Liberation Mono", "Courier New", monospace;
    font-size: 12px;
    white-space: pre-wrap;
    word-break: break-word;
    color: rgba(255, 255, 255, 0.88);
  }

  .toast {
    position: fixed;
    left: 50%;
    bottom: 18px;
    transform: translateX(-50%);
    background: rgba(10, 12, 18, 0.86);
    border: 1px solid rgba(255, 255, 255, 0.14);
    border-radius: 999px;
    padding: 10px 14px;
    font-size: 13px;
    box-shadow: 0 18px 60px rgba(0, 0, 0, 0.35);
    z-index: 10;
  }
</style>
