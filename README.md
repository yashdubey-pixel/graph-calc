# graph-calc
      --border: currentColor;
    }
    html[data-contrast="high"][data-theme="dark"],
    html[data-contrast="high"][data-theme="ocean"],
    html[data-contrast="high"][data-theme="forest"],
    html[data-contrast="high"][data-theme="rose"] {
      --text: #ffffff;
      --muted: #d1d9e0;
      --border: #6e7b8b;
    }
    html[data-contrast="high"][data-theme="light"] {
      --text: #000000;
      --muted: #24292f;
      --border: #24292f;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    code, pre, .font-mono {
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
    }

    .surface {
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }
    .surface-2 {
      background-color: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
    }
    .muted { color: var(--muted); }
    .accent-text { color: var(--accent); }
    .accent-bg { background-color: var(--accent-soft); color: var(--accent); }
    .border-theme { border-color: var(--border); }

    .nav-link {
      color: var(--muted);
      transition: color 0.2s, background-color 0.2s;
    }
    .nav-link:hover, .nav-link.active {
      color: var(--text);
      background-color: var(--accent-soft);
    }

    /* Accordion animation */
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease;
    }
    .accordion-item.open .accordion-content {
      max-height: 1200px;
    }
    .accordion-item.open .accordion-chevron {
      transform: rotate(180deg);
    }
    .accordion-chevron {
      transition: transform 0.25s ease;
    }

    /* Subtle hero math grid */
    .hero-grid-bg {
      background-image:
        linear-gradient(to right, rgba(139, 148, 158, 0.08) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(139, 148, 158, 0.08) 1px, transparent 1px);
      background-size: 36px 36px;
    }

    /* Pulse indicator for audio preview */
    @keyframes eqPulse {
      0%, 100% { transform: scaleY(0.35); }
      50% { transform: scaleY(1); }
    }
    .eq-bar {
      width: 3px;
      height: 14px;
      background: var(--accent);
      border-radius: 2px;
      transform-origin: bottom;
      transition: opacity 0.2s;
    }
    .playing .eq-bar:nth-child(1) { animation: eqPulse 0.45s ease-in-out infinite; }
    .playing .eq-bar:nth-child(2) { animation: eqPulse 0.35s ease-in-out 0.1s infinite; }
    .playing .eq-bar:nth-child(3) { animation: eqPulse 0.5s ease-in-out 0.2s infinite; }

    /* Toast */
    #toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 60;
      transform: translateY(16px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s, transform 0.2s;
    }
    #toast.show {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body class="antialiased overflow-x-hidden">

  <!-- Sticky Top Navigation Bar -->
  <header class="sticky top-0 z-50 backdrop-blur-md border-b border-theme" style="background-color: color-mix(in srgb, var(--bg) 82%, transparent);">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <a href="#top" class="flex items-center gap-2.5 font-semibold tracking-tight text-sm sm:text-base whitespace-nowrap">
        <span class="w-8 h-8 rounded-lg flex items-center justify-center accent-bg border border-theme font-mono font-bold text-sm">f(x)</span>
        <span>Interactive Graphing Studio</span>
      </a>

      <nav class="hidden md:flex items-center gap-1 text-sm">
        <a href="#flagship" class="nav-link px-3 py-1.5 rounded-lg">Flagship</a>
        <a href="#explorer" class="nav-link px-3 py-1.5 rounded-lg">Feature Index</a>
        <a href="#commands" class="nav-link px-3 py-1.5 rounded-lg">Command Syntax</a>
      </nav>

      <!-- Live Theme & Contrast Switcher -->
      <div class="flex items-center gap-2">
        <select id="themeSelect" aria-label="Select Theme" class="surface-2 text-xs sm:text-sm px-2.5 py-1.5 outline-none cursor-pointer">
          <option value="system">System</option>
          <option value="dark" selected>Dark</option>
          <option value="light">Light</option>
          <option value="ocean">Ocean</option>
          <option value="forest">Forest</option>
          <option value="rose">Rose</option>
        </select>
        <button id="contrastToggle" type="button" class="surface-2 text-xs sm:text-sm px-2.5 py-1.5 font-medium cursor-pointer whitespace-nowrap hover:opacity-85 transition" title="Toggle High Contrast">
          Contrast: <span id="contrastLabel">Normal</span>
        </button>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- Hero Section -->
    <section class="relative overflow-hidden border-b border-theme hero-grid-bg">
      <canvas id="heroCanvas" class="absolute inset-0 w-full h-full pointer-events-none opacity-45"></canvas>
      <div class="relative max-w-6xl mx-auto px-4 sm:px-6 py-20 sm:py-28">
        <div class="max-w-3xl">
          <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-medium accent-bg border border-theme mb-6">
            <span class="w-1.5 h-1.5 rounded-full" style="background: var(--accent);"></span>
            Interactive HTML Documentation
          </span>
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight mb-5">
            Interactive Graphing &amp; Analysis Engine
          </h1>
          <p class="text-base sm:text-lg muted leading-relaxed max-w-2xl mb-8">
            A unified <strong>Cartesian</strong>, <strong>Polar</strong>, and <strong>Complex (Argand)</strong> plotting studio featuring symbolic calculus analysis, natural-language geometric constructions, and real-time Web Audio sonification.
          </p>
          <div class="flex flex-wrap items-center gap-3">
            <a href="#flagship" class="px-5 py-3 rounded-xl font-semibold text-sm transition hover:opacity-90" style="background-color: var(--accent); color: #0b1118;">
              Explore Flagship Features
            </a>
            <a href="#explorer" class="surface px-5 py-3 rounded-xl font-semibold text-sm transition hover:opacity-90">
              Full Feature Index
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Flagship Selling Points Section -->
    <section id="flagship" class="max-w-6xl mx-auto px-4 sm:px-6 py-16 sm:py-24">
      <div class="mb-12">
        <p class="text-xs font-semibold uppercase tracking-widest accent-text mb-2">Core Capabilities</p>
        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">5 Flagship Selling Points</h2>
        <p class="muted mt-2 max-w-2xl">The standout features that elevate this engine from a standard curve plotter into a complete mathematical workspace.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- 1. Function Analysis Option -->
        <article class="surface p-6 flex flex-col justify-between lg:col-span-2">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="font-mono text-xs px-2.5 py-1 rounded-md accent-bg font-semibold">01 / FLAGSHIP</span>
              <span class="text-xs muted font-mono">d/dx · ∫ f(x)dx</span>
            </div>
            <h3 class="text-xl font-bold mb-2">Function Analysis Option</h3>
            <p class="text-sm muted leading-relaxed mb-5">
              Dedicated symbolic analysis page delivering step-level calculus insights across every plotted expression:
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm">
              <div class="surface-2 p-3">
                <div class="font-semibold mb-1">Symbolic Differentiation</div>
                <div class="muted text-xs">Chain, product, quotient, and power rules computed symbolically.</div>
              </div>
              <div class="surface-2 p-3">
                <div class="font-semibold mb-1">Antiderivatives &amp; Integrals</div>
                <div class="muted text-xs">Partial symbolic indefinite integrals paired with numeric verification.</div>
              </div>
              <div class="surface-2 p-3">
                <div class="font-semibold mb-1">Curve Behavior</div>
                <div class="muted text-xs">Domain/range, monotonicity, extrema, inflections, asymptotes, symmetry &amp; period.</div>
              </div>
              <div class="surface-2 p-3">
                <div class="font-semibold mb-1">Coordinate &amp; Argand Intel</div>
                <div class="muted text-xs">Coordinate conversions plus Argand point lists, sums, and conic/line classification.</div>
              </div>
            </div>
          </div>
        </article>

        <!-- 2. Polar & Complex Graphs -->
        <article class="surface p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="font-mono text-xs px-2.5 py-1 rounded-md accent-bg font-semibold">02 / FLAGSHIP</span>
              <span class="text-xs muted font-mono">r(θ) · z ∈ ℂ</span>
            </div>
            <h3 class="text-xl font-bold mb-2">Polar &amp; Complex Graphs</h3>
            <p class="text-sm muted leading-relaxed mb-4">
              Switch seamlessly between coordinate systems with independent formula sets per mode.
            </p>
            <ul class="space-y-2.5 text-sm">
              <li class="flex gap-2">
                <span class="accent-text font-bold">•</span>
                <span><strong>Polar:</strong> <code class="text-xs">r = f(θ)</code> with radial rings, angle labels (<code class="text-xs">0</code> to <code class="text-xs">11π/6</code>), and configurable θ sweep (<code class="text-xs">2π</code>, <code class="text-xs">4π</code>, <code class="text-xs">12π</code>).</span>
              </li>
              <li class="flex gap-2">
                <span class="accent-text font-bold">•</span>
                <span><strong>Argand Plane:</strong> Complex expressions using <code class="text-xs">z</code>, <code class="text-xs">i</code>, <code class="text-xs">z̄</code> (<code class="text-xs">conj</code>), <code class="text-xs">|z|</code>, <code class="text-xs">arg</code>, <code class="text-xs">re</code>, <code class="text-xs">im</code>, complex inequalities/regions, and Newton-based root/point finding.</span>
              </li>
            </ul>
          </div>
        </article>

        <!-- 3. Audio & Visual Animation -->
        <article class="surface p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="font-mono text-xs px-2.5 py-1 rounded-md accent-bg font-semibold">03 / FLAGSHIP</span>
              <span class="text-xs muted font-mono">Web Audio API</span>
            </div>
            <h3 class="text-xl font-bold mb-2">Audio &amp; Visual Animation</h3>
            <p class="text-sm muted leading-relaxed mb-4">
              Sweeps along any plotted function while mapping pitch directly from <code class="text-xs">|y|</code> (or <code class="text-xs">r</code>) for auditory curve inspection.
            </p>
            <div class="flex flex-wrap gap-2 text-xs font-mono mb-5">
              <span class="surface-2 px-2 py-1">20 s</span>
              <span class="surface-2 px-2 py-1">60 s</span>
              <span class="surface-2 px-2 py-1">200 s</span>
              <span class="surface-2 px-2 py-1">1000 s</span>
              <span class="surface-2 px-2 py-1">f = custom</span>
            </div>
          </div>
          <div class="surface-2 p-3 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <div id="eqBars" class="flex items-end gap-0.5 h-4">
                <div class="eq-bar opacity-40"></div>
                <div class="eq-bar opacity-40"></div>
                <div class="eq-bar opacity-40"></div>
              </div>
              <div class="text-xs">
                <div class="font-semibold">Live Demo</div>
                <div class="muted">Sine sweep preview</div>
              </div>
            </div>
            <button id="previewToneBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold cursor-pointer transition hover:opacity-90" style="background-color: var(--accent); color: #0b1118;">
              Preview Tone
            </button>
          </div>
        </article>

        <!-- 4. Marked Points Instruction Feature -->
        <article class="surface p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="font-mono text-xs px-2.5 py-1 rounded-md accent-bg font-semibold">04 / FLAGSHIP</span>
              <span class="text-xs muted font-mono">cmd bar</span>
            </div>
            <h3 class="text-xl font-bold mb-2">Marked Points Instructions</h3>
            <p class="text-sm muted leading-relaxed mb-4">
              Tap to pin labeled points (<code class="text-xs">A, B, C…</code>) on curves or free spots, unlocking a natural-language command bar supporting multi-step instructions (<code class="text-xs">1)</code>, <code class="text-xs">;</code>).
            </p>
            <ul class="space-y-2 text-xs muted">
              <li><strong style="color: var(--text);">Measurements:</strong> distance/length, midpoint, slope/gradient, angle, polygon area.</li>
              <li><strong style="color: var(--text);">Constructions &amp; Fits:</strong> lines, perpendicular bisectors, parallel/perpendicular lines, tangents, circles (radius, diameter, center, 3 points), parabolas, polynomial/curve fitting (up to 8 points), triangles/polygons.</li>
            </ul>
          </div>
        </article>

        <!-- 5. Tangent & Integral Options -->
        <article class="surface p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <span class="font-mono text-xs px-2.5 py-1 rounded-md accent-bg font-semibold">05 / FLAGSHIP</span>
              <span class="text-xs muted font-mono">dy/dx · Gauss</span>
            </div>
            <h3 class="text-xl font-bold mb-2">Tangent &amp; Integral Options</h3>
            <p class="text-sm muted leading-relaxed mb-4">
              Precision numerical calculus tools integrated directly onto the interactive canvas.
            </p>
            <ul class="space-y-2.5 text-sm">
              <li class="flex gap-2">
                <span class="accent-text font-bold">•</span>
                <span><strong>Tangents:</strong> Live <code class="text-xs">dy/dx</code> (<code class="text-xs">dr/dθ</code> in polar), tangent line drawing, click-to-set coordinates, and <em>Sweep tangent</em> animation.</span>
              </li>
              <li class="flex gap-2">
                <span class="accent-text font-bold">•</span>
                <span><strong>Definite Integrals:</strong> Adaptive Gauss quadrature over <code class="text-xs">x</code> or <code class="text-xs">y</code> ranges, branch selection for implicit curves, shaded region, and both signed &amp; shaded area readouts.</span>
              </li>
            </ul>
          </div>
        </article>
      </div>
    </section>

    <!-- Interactive Feature Explorer -->
    <section id="explorer" class="max-w-6xl mx-auto px-4 sm:px-6 py-16 border-t border-theme">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">
        <div>
          <p class="text-xs font-semibold uppercase tracking-widest accent-text mb-2">Full Specification</p>
          <h2 class="text-3xl font-bold tracking-tight">Interactive Feature Explorer</h2>
        </div>
        <div class="w-full md:w-80">
          <input id="featureSearch" type="search" placeholder="Filter features (e.g. polar, undo, Gauss)…" class="w-full surface-2 px-4 py-2.5 text-sm outline-none focus:ring-2" style="--tw-ring-color: var(--accent);" />
        </div>
      </div>

      <div id="accordionList" class="space-y-3">
        <!-- Category 1: Coordinate Modes & Plotting -->
        <div class="accordion-item surface open" data-keywords="cartesian polar argand complex explicit implicit inequalities shading color palette domain range restrictions endpoints slider pretty notation">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Coordinate Modes &amp; Plotting</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Cartesian coordinates:</strong> Explicit functions (<code class="text-xs">y = f(x)</code>), implicit equations (<code class="text-xs">=</code>), and inequalities (<code class="text-xs">&lt;, ≤, &gt;, ≥</code>) with shaded regions and dashed/solid boundaries.</li>
              <li><strong style="color: var(--text);">Polar coordinates:</strong> Polar functions (<code class="text-xs">r = f(θ)</code>), polar grid with radial rings and angle labels (<code class="text-xs">0</code> to <code class="text-xs">11π/6</code>), and configurable θ sweep range (<code class="text-xs">2π, 4π, 12π</code>).</li>
              <li><strong style="color: var(--text);">Argand plane (complex numbers):</strong> Complex expressions with <code class="text-xs">z</code>, <code class="text-xs">i</code>, and <code class="text-xs">z̄</code> (<code class="text-xs">conj</code>), modulus (<code class="text-xs">|z|</code>), argument (<code class="text-xs">arg</code>), <code class="text-xs">re</code>, <code class="text-xs">im</code>, complex inequalities/regions, and Newton-based root/point finding for equations.</li>
              <li>
                <strong style="color: var(--text);">Multiple functions &amp; customization:</strong> Add/remove multiple rows, keep separate formula sets per mode, and pick colors from a 6-color palette:
                <span class="inline-flex flex-wrap items-center gap-2 ml-2 align-middle">
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#3b82f6"></span>Blue</span>
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#ef4444"></span>Red</span>
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#22c55e"></span>Green</span>
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#f97316"></span>Orange</span>
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#a855f7"></span>Purple</span>
                  <span class="inline-flex items-center gap-1 text-xs surface-2 px-2 py-0.5"><span class="w-2.5 h-2.5 rounded-full" style="background:#14b8a6"></span>Teal</span>
                </span>
              </li>
              <li><strong style="color: var(--text);">Domain/range restrictions &amp; endpoints:</strong> Inline restrictions (e.g., <code class="text-xs">(-9&lt;x&lt;0)</code>, <code class="text-xs">{y≥0}</code>, <code class="text-xs">(0&lt;θ&lt;π)</code>) with filled (closed) or hollow (open) boundary markers.</li>
              <li><strong style="color: var(--text);">Parameter sliders:</strong> Automatic sliders (with range slider and numeric input) for single-letter constants used in formulas.</li>
              <li><strong style="color: var(--text);">Pretty notation preview:</strong> Renders <code class="text-xs">abs(...)</code> as <code class="text-xs">|...|</code> and <code class="text-xs">^</code> exponents as superscripts when inputs aren't focused.</li>
            </ul>
          </div>
        </div>

        <!-- Category 2: Interactive Canvas & Navigation -->
        <div class="accordion-item surface" data-keywords="pan zoom pinch reset hover readout pointer undo redo history 100 steps">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Interactive Canvas &amp; Navigation</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Fluid controls:</strong> Drag to pan, scroll/pinch to zoom, <code class="text-xs">+</code> / <code class="text-xs">−</code> buttons, and Reset view.</li>
              <li><strong style="color: var(--text);">Live hover/pointer readout:</strong> <code class="text-xs">x, y</code> in Cartesian; <code class="text-xs">r, θ</code> in Polar; <code class="text-xs">z, |z|, arg z</code> in Argand.</li>
              <li><strong style="color: var(--text);">Undo / Redo history:</strong> Up to 100 steps tracking mode, formulas, constants, and marked points.</li>
            </ul>
          </div>
        </div>

        <!-- Category 3: Key Points, Marked Points & Text Instructions -->
        <div class="accordion-item surface" data-keywords="key points axis crossings local maxima minima inflection legend tap to mark points A B C command bar measurements distance midpoint slope angle area constructions circles parabolas polynomial fit">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Key Points, Marked Points &amp; Text Instructions</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Highlight key points:</strong> Detects and color-codes axis crossings, local maxima, local minima, and inflection points with a legend.</li>
              <li><strong style="color: var(--text);">Tap-to-mark points:</strong> Pin labeled points (<code class="text-xs">A, B, C…</code>) on curves (or free spots once a curve point is marked); tap again to remove, or Clear points.</li>
              <li><strong style="color: var(--text);">Natural-language point instructions (cmd bar):</strong> Appears once points are marked; supports multi-step instructions (<code class="text-xs">1)</code>, <code class="text-xs">;</code>) using marked points and/or typed coordinates to compute measurements (distance/length, midpoint, slope/gradient, angle, polygon area) and constructions/fits (lines, perpendicular bisectors, parallel/perpendicular lines, tangents, circles by radius/diameter/center/3 points, parabolas, polynomial/curve fitting up to 8 points, triangles/polygons).</li>
            </ul>
          </div>
        </div>

        <!-- Category 4: Calculus & Analysis Tools -->
        <div class="accordion-item surface" data-keywords="tangent dy/dx dr/dθ sweep integral gauss quadrature branch area symbolic differentiation antiderivative domain range asymptotes symmetry period">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Calculus &amp; Analysis Tools</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Tangent properties:</strong> Displays <code class="text-xs">dy/dx</code> (and <code class="text-xs">dr/dθ</code> in polar), draws the tangent line, supports click-to-set coordinates, and includes a Sweep tangent animation.</li>
              <li><strong style="color: var(--text);">Definite integrals:</strong> Adaptive Gauss quadrature over <code class="text-xs">x</code> or <code class="text-xs">y</code> ranges (including branch selection for implicit/multi-branch curves), shaded area between curve and axis, and both signed integral and shaded area readouts.</li>
              <li><strong style="color: var(--text);">Function analysis page:</strong> Symbolic differentiation (chain/product/quotient/power rules), partial symbolic antiderivatives/indefinite integrals, domain/range, monotonicity, extrema, inflections, asymptotes, symmetry, period, coordinate conversions, and (on the Argand plane) point lists/sums or conic/line classification.</li>
            </ul>
          </div>
        </div>

        <!-- Category 5: Audio & Animation -->
        <div class="accordion-item surface" data-keywords="audio video animation web audio sonification pitch sweep duration 20s 60s 200s 1000s volume frequency formula">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Audio &amp; Animation</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Animate + Web Audio sonification:</strong> Sweeps along a function while playing a pitch mapped from <code class="text-xs">|y|</code> (or <code class="text-xs">r</code>).</li>
              <li><strong style="color: var(--text);">Configurable playback:</strong> Selectable sweep durations (<code class="text-xs">20 s, 60 s, 200 s, 1000 s</code>), volume slider, and a custom Frequency formula (<code class="text-xs">f = ...</code>).</li>
            </ul>
          </div>
        </div>

        <!-- Category 6: Profile, Themes & Sharing -->
        <div class="accordion-item surface" data-keywords="themes contrast system light dark ocean forest rose localstorage save rename private public base64 share code import">
          <button type="button" class="accordion-trigger w-full px-5 py-4 flex items-center justify-between text-left cursor-pointer">
            <span class="font-semibold text-base">Profile, Themes &amp; Sharing</span>
            <span class="accordion-chevron muted text-xs">▼</span>
          </button>
          <div class="accordion-content px-5 pb-5">
            <ul class="space-y-3 text-sm muted border-t border-theme pt-4">
              <li><strong style="color: var(--text);">Themes &amp; contrast:</strong> System, Light, Dark, Ocean, Forest, and Rose palettes, plus Normal or High contrast (with fallback notice if storage is blocked).</li>
              <li><strong style="color: var(--text);">Saved graphs &amp; share codes:</strong> Save graphs to <code class="text-xs">localStorage</code>, rename, toggle Private/Public, open saved graphs, export/copy Base64 share codes (with author/ID metadata), and import shared graphs.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- Command Bar Syntax Cheat-Sheet -->
    <section id="commands" class="max-w-6xl mx-auto px-4 sm:px-6 py-16 border-t border-theme">
      <div class="mb-8">
        <p class="text-xs font-semibold uppercase tracking-widest accent-text mb-2">Cheat-Sheet</p>
        <h2 class="text-3xl font-bold tracking-tight">Command Bar Syntax Examples</h2>
        <p class="muted mt-2">Click any copy button to copy a ready-to-use natural-language instruction snippet.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="surface p-4 flex items-start justify-between gap-3">
          <div>
            <div class="text-xs muted mb-1">Distance &amp; Midpoint</div>
            <code class="text-sm font-mono">1) distance A B ; 2) midpoint A B</code>
          </div>
          <button type="button" class="copy-btn surface-2 px-2.5 py-1 text-xs font-medium cursor-pointer shrink-0 hover:opacity-80" data-copy="1) distance A B ; 2) midpoint A B">Copy</button>
        </div>

        <div class="surface p-4 flex items-start justify-between gap-3">
          <div>
            <div class="text-xs muted mb-1">Circle Through 3 Points</div>
            <code class="text-sm font-mono">circle through A, B, C</code>
          </div>
          <button type="button" class="copy-btn surface-2 px-2.5 py-1 text-xs font-medium cursor-pointer shrink-0 hover:opacity-80" data-copy="circle through A, B, C">Copy</button>
        </div>

        <div class="surface p-4 flex items-start justify-between gap-3">
          <div>
            <div class="text-xs muted mb-1">Perpendicular Bisector &amp; Angle</div>
            <code class="text-sm font-mono">perpendicular bisector A B ; angle A B C</code>
          </div>
          <button type="button" class="copy-btn surface-2 px-2.5 py-1 text-xs font-medium cursor-pointer shrink-0 hover:opacity-80" data-copy="perpendicular bisector A B ; angle A B C">Copy</button>
        </div>

        <div class="surface p-4 flex items-start justify-between gap-3">
          <div>
            <div class="text-xs muted mb-1">Polynomial Curve Fit (up to 8 pts)</div>
            <code class="text-sm font-mono">fit polynomial A B C D</code>
          </div>
          <button type="button" class="copy-btn surface-2 px-2.5 py-1 text-xs font-medium cursor-pointer shrink-0 hover:opacity-80" data-copy="fit polynomial A B C D">Copy</button>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="border-t border-theme py-10 mt-8">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm muted">
      <div>Interactive Graphing Studio · Self-contained HTML README</div>
      <a href="#top" class="surface-2 px-3 py-1.5 text-xs font-medium hover:opacity-85 transition" style="color: var(--text);">↑ Back to top</a>
    </div>
  </footer>

  <!-- Toast notification -->
  <div id="toast" class="surface px-4 py-2.5 text-xs font-medium shadow-lg">Copied to clipboard!</div>

  <script>
    // Theme & Contrast Switcher
    const htmlEl = document.documentElement;
    const themeSelect = document.getElementById('themeSelect');
    const contrastToggle = document.getElementById('contrastToggle');
    const contrastLabel = document.getElementById('contrastLabel');

    function applyTheme(val) {
      if (val === 'system') {
        const prefersLight = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches;
        htmlEl.setAttribute('data-theme', prefersLight ? 'light' : 'dark');
      } else {
        htmlEl.setAttribute('data-theme', val);
      }
    }
    themeSelect.addEventListener('change', (e) => applyTheme(e.target.value));
    contrastToggle.addEventListener('click', () => {
      const next = htmlEl.getAttribute('data-contrast') === 'high' ? 'normal' : 'high';
      htmlEl.setAttribute('data-contrast', next);
      contrastLabel.textContent = next === 'high' ? 'High' : 'Normal';
    });

    // Subtle animated sine/polar hero curve
    const canvas = document.getElementById('heroCanvas');
    const ctx = canvas.getContext('2d');
    let phase = 0;
    function resizeHero() {
      canvas.width = canvas.offsetWidth;
      canvas.height = canvas.offsetHeight;
    }
    function drawHero() {
      const w = canvas.width, h = canvas.height;
      ctx.clearRect(0, 0, w, h);
      const accent = getComputedStyle(htmlEl).getPropertyValue('--accent').trim() || '#58a6ff';
      ctx.strokeStyle = accent;
      ctx.lineWidth = 1.6;
      ctx.beginPath();
      for (let x = 0; x <= w; x += 6) {
        const y = h * 0.52 + Math.sin(x * 0.008 + phase) * 58 + Math.cos(x * 0.004 - phase * 0.7) * 24;
        if (x === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
      }
      ctx.stroke();
      phase += 0.012;
      requestAnimationFrame(drawHero);
    }
    window.addEventListener('resize', resizeHero);
    resizeHero();
    drawHero();

    // Accordion logic
    document.querySelectorAll('.accordion-trigger').forEach(btn => {
      btn.addEventListener('click', () => {
        btn.parentElement.classList.toggle('open');
      });
    });

    // Live feature search/filter
    const searchInput = document.getElementById('featureSearch');
    const items = document.querySelectorAll('.accordion-item');
    searchInput.addEventListener('input', () => {
      const q = searchInput.value.trim().toLowerCase();
      items.forEach(item => {
        const text = (item.textContent + ' ' + (item.dataset.keywords || '')).toLowerCase();
        const match = !q || text.includes(q);
        item.style.display = match ? '' : 'none';
        if (match && q) item.classList.add('open');
      });
    });

    // Copy buttons (using execCommand for iframe compatibility)
    const toast = document.getElementById('toast');
    let toastTimer;
    function showToast(msg) {
      toast.textContent = msg;
      toast.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove('show'), 1800);
    }
    document.querySelectorAll('.copy-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const text = btn.dataset.copy;
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast('Copied: ' + text);
        } catch (err) {
          showToast('Copy failed');
        }
        document.body.removeChild(ta);
      });
    });

    // Interactive Web Audio Sonification Preview
    const previewBtn = document.getElementById('previewToneBtn');
    const eqBars = document.getElementById('eqBars');
    let audioCtx = null;
    let isPlaying = false;
    previewBtn.addEventListener('click', () => {
      if (isPlaying) return;
      try {
        audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        const now = audioCtx.currentTime;
        osc.frequency.setValueAtTime(260, now);
        osc.frequency.exponentialRampToValueAtTime(660, now + 0.65);
        osc.frequency.exponentialRampToValueAtTime(390, now + 1.2);
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.exponentialRampToValueAtTime(0.12, now + 0.1);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 1.25);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 1.3);

        isPlaying = true;
        eqBars.classList.add('playing');
        previewBtn.textContent = 'Playing…';
        setTimeout(() => {
          isPlaying = false;
          eqBars.classList.remove('playing');
          previewBtn.textContent = 'Preview Tone';
        }, 1300);
      } catch (e) {
        showToast('Web Audio not available in this browser');
      }
    });
  </script>
</body>
</html>
