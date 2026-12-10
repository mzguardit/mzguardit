<p align="center">
  <img src="./ai-exploit-hunter.svg" alt="AI Exploit Hunter" />
</p>

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 860 285" width="860" height="285" role="img" aria-label="ExploitFinder AI Bug &amp; Exploit Detection">
  <defs>
    <linearGradient id="aiLaser" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#58a6ff" stop-opacity="0"/>
      <stop offset="50%" stop-color="#ff7b72" stop-opacity="0.40"/>
      <stop offset="100%" stop-color="#58a6ff" stop-opacity="0"/>
    </linearGradient>
    <style>
      .bg { fill: #0d1117; stroke: #30363d; stroke-width: 1.5; }
      .title { font: 600 12px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; fill: #8b949e; }
      .ascii { font: 13px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; fill: #58a6ff; white-space: pre; }
      .bug { fill: #ff7b72; font-weight: bold; animation: threatPulse 1.6s ease-in-out infinite; }
      .node { fill: #3fb950; font-weight: bold; }
      .term { font: 13px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; fill: #c9d1d9; white-space: pre; }
      .cmd { fill: #3fb950; font-weight: bold; }
      .ai { fill: #d2a8ff; font-weight: bold; }
      .warn { fill: #ff7b72; font-weight: bold; }
      .cyan { fill: #58a6ff; font-weight: bold; }
      .dim { fill: #8b949e; }

      .scan { animation: laserSweep 3.2s ease-in-out infinite; }
      .cursor { fill: #3fb950; animation: blink 1s step-end infinite; }

      .l1 { opacity: 0; animation: show 0.15s forwards 0.2s; }
      .l2 { opacity: 0; animation: show 0.20s forwards 0.8s; }
      .l3 { opacity: 0; animation: show 0.20s forwards 1.4s; }
      .l4 { opacity: 0; animation: show 0.20s forwards 2.0s; }
      .l5 { opacity: 0; animation: show 0.20s forwards 2.7s; }
      .l6 { opacity: 0; animation: show 0.20s forwards 3.3s; }
      .l7 { opacity: 0; animation: show 0.20s forwards 3.8s; }

      .bar-fill {
        fill: #3fb950;
        transform-box: fill-box;
        transform-origin: left center;
        transform: scaleX(0);
        animation: fillProgress 1.3s cubic-bezier(0.22, 1, 0.36, 1) forwards 3.6s;
      }

      @keyframes laserSweep {
        0%, 100% { transform: translateY(68px); }
        50% { transform: translateY(215px); }
      }
      @keyframes threatPulse {
        0%, 100% { opacity: 1; fill: #ff7b72; }
        50% { opacity: 0.45; fill: #ffa657; }
      }
      @keyframes blink {
        0%, 49% { opacity: 1; }
        50%, 100% { opacity: 0; }
      }
      @keyframes show {
        to { opacity: 1; }
      }
      @keyframes fillProgress {
        to { transform: scaleX(1); }
      }
    </style>
  </defs>

  <!-- Terminal Frame -->
  <rect class="bg" x="1" y="1" width="858" height="283" rx="10"/>
  <line x1="1" y1="36" x2="859" y2="36" stroke="#30363d" stroke-width="1"/>
  <circle cx="22" cy="19" r="5.5" fill="#ff5f56"/>
  <circle cx="40" cy="19" r="5.5" fill="#ffbd2e"/>
  <circle cx="58" cy="19" r="5.5" fill="#27c93f"/>
  <text class="title" x="430" y="23" text-anchor="middle">exploitfinder-ai — neural-vuln-scanner v2.6</text>

  <!-- Left: ASCII AI Target & Bug Crosshair -->
  <g transform="translate(24, 62)">
    <text class="ascii" y="0"   xml:space="preserve">  <tspan class="ai">[ NEURAL BUG HUNTER ]</tspan></text>
    <text class="ascii" y="24"  xml:space="preserve">        \   |   /</text>
    <text class="ascii" y="40"  xml:space="preserve">     '.  '. | .'  .'</text>
    <text class="ascii" y="56"  xml:space="preserve">       .---(<tspan class="node">*</tspan>)---.</text>
    <text class="ascii" y="72"  xml:space="preserve">   ---( <tspan class="bug">[ 0xBUG ]</tspan> )---</text>
    <text class="ascii" y="88"  xml:space="preserve">      /|  =====  |\</text>
    <text class="ascii" y="104" xml:space="preserve">     / |  =====  | \</text>
    <text class="ascii" y="120" xml:space="preserve">       '. \___/ .'</text>
    <text class="ascii" y="136" xml:space="preserve">     .'  .' | '.  '.</text>
    <text class="ascii" y="152" xml:space="preserve">        /   |   \</text>
    <text class="ascii" y="182" xml:space="preserve">  <tspan class="dim">AI-CONFIDENCE:</tspan> <tspan class="node">99.8%</tspan></text>
  </g>

  <!-- Neural Laser Sweep -->
  <rect class="scan" x="22" y="0" width="215" height="20" fill="url(#aiLaser)" rx="4"/>

  <!-- Vertical Divider -->
  <line x1="258" y1="50" x2="258" y2="262" stroke="#21262d" stroke-width="1.5"/>

  <!-- Right: AI Exploit Detection Pipeline -->
  <g transform="translate(282, 72)">
    <text class="term l1" y="0"   xml:space="preserve"><tspan class="cmd">$</tspan> ./exploitfinder --ai-audit --deep ./kernel_drv.sys</text>
    <text class="term l2" y="28"  xml:space="preserve"><tspan class="ai">[AI-CORE]</tspan> Local Neural Weights + AST + YARA Loaded</text>
    <text class="term l3" y="54"  xml:space="preserve"><tspan class="cyan">[TRACE]</tspan>   Scanning Control-Flow &amp; Heap Sinks...</text>
    <text class="term l4" y="84"  xml:space="preserve"><tspan class="warn">[EXPLOIT]</tspan> Heap Overflow @ <tspan class="warn">0x7FF4A2B0</tspan> <tspan class="dim">(CVSS 9.8)</tspan></text>
    <text class="term l5" y="110" xml:space="preserve"><tspan class="ai">[AI-GEN]</tspan>  Synthesizing Bounds Guard &amp; Patch Diff...</text>
    <text class="term l6" y="136" xml:space="preserve"><tspan class="cmd">[PATCHED]</tspan> Exploit Chain Neutralized · Zero-Day Safe</text>

    <g class="l7" transform="translate(0, 162)">
      <text class="term" y="12" xml:space="preserve"><tspan class="cyan">SHIELD:</tspan>  [</text>
      <rect x="82" y="1" width="165" height="12" fill="#21262d" rx="2"/>
      <rect class="bar-fill" x="82" y="1" width="165" height="12" rx="2"/>
      <text class="term" x="252" y="12" xml:space="preserve">] 100% SECURE</text>
      <rect class="cursor" x="364" y="0" width="8" height="14"/>
    </g>
  </g>
</svg>
