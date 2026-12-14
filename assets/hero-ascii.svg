<svg xmlns="http://www.w3.org/2000/svg"
     width="1200" height="380" viewBox="0 0 1200 380"
     role="img" aria-labelledby="title desc">
  <title id="title">ali@kali:~ — Ali Ozdas ASCII Terminal Banner</title>
  <desc id="desc">Terminal-styled ASCII art banner for Ali Ozdas in ANSI Shadow style: Computer Engineer, Full-Stack Systems, Applied AI, Open-Source First.</desc>

  <defs>
    <!-- Deeper Terminal Green to White Gradient with full-width sheen sweep -->
    <linearGradient id="asciiGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#16a34a"/>
      <stop offset="0%" stop-color="#4ade80">
        <animate attributeName="offset" values="-0.2;0.8;-0.2" dur="6s" repeatCount="indefinite"/>
      </stop>
      <stop offset="15%" stop-color="#ffffff">
        <animate attributeName="offset" values="0.0;1.0;0.0" dur="6s" repeatCount="indefinite"/>
      </stop>
      <stop offset="30%" stop-color="#86efac">
        <animate attributeName="offset" values="0.2;1.2;0.2" dur="6s" repeatCount="indefinite"/>
      </stop>
      <stop offset="100%" stop-color="#f8fafc"/>
    </linearGradient>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d1117"/>
      <stop offset="100%" stop-color="#131722"/>
    </linearGradient>
    <pattern id="scanlines" width="4" height="4" patternUnits="userSpaceOnUse">
      <line x1="0" y1="0" x2="4" y2="0" stroke="#ffffff" stroke-opacity="0.015" stroke-width="1"/>
    </pattern>
    <!-- Glow for ASCII block: blurred copy underneath, alpha gamma keeps halo tight so block pattern stays crisp -->
    <filter id="asciiGlow" x="-20%" y="-60%" width="140%" height="220%">
      <feGaussianBlur stdDeviation="5.5" result="blur"/>
      <feComponentTransfer in="blur" result="glow">
        <feFuncA type="gamma" amplitude="1" exponent="2" offset="0"/>
      </feComponentTransfer>
      <feMerge>
        <feMergeNode in="glow"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- Terminal Window Frame -->
  <rect width="1200" height="380" rx="16" fill="url(#bgGrad)" stroke="#292e42" stroke-width="1.5"/>
  <rect width="1200" height="380" rx="16" fill="url(#scanlines)"/>

  <!-- Title Bar -->
  <path d="M0 16 Q0 0 16 0 L1184 0 Q1200 0 1200 16 L1200 42 L0 42 Z" fill="#161b22"/>
  <line x1="0" y1="42" x2="1200" y2="42" stroke="#292e42" stroke-width="1"/>

  <!-- Window Controls -->
  <circle cx="26" cy="21" r="6.5" fill="#f7768e"/>
  <circle cx="48" cy="21" r="6.5" fill="#e0af68"/>
  <circle cx="70" cy="21" r="6.5" fill="#9ece6a"/>

  <!-- Title Bar Labels & Online Pulse -->
  <text x="600" y="26" text-anchor="middle" font-family="Consolas, 'Courier New', monospace" font-size="14" font-weight="600" fill="#787c99">ali@kali: ~ — zsh</text>
  <text x="1084" y="26" text-anchor="end" font-family="Consolas, 'Courier New', monospace" font-size="13" fill="#565f89">utf-8 · tty1</text>
  <circle cx="1102" cy="21" r="4" fill="none" stroke="#22c55e" stroke-width="1.2">
    <animate attributeName="r" values="4;9;4" dur="2.4s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0.6;0;0.6" dur="2.4s" repeatCount="indefinite"/>
  </circle>
  <circle cx="1102" cy="21" r="4" fill="#22c55e">
    <animate attributeName="opacity" values="1;0.45;1" dur="2.4s" repeatCount="indefinite"/>
  </circle>
  <text x="1114" y="25" font-family="Consolas, 'Courier New', monospace" font-size="13" font-weight="600" fill="#22c55e">online</text>

  <!-- Top Prompt -->
  <g transform="translate(56, 74)" font-family="Consolas, 'Courier New', monospace" font-size="16">
    <text x="0" y="0" font-weight="700" fill="#22c55e">ali@kali</text>
    <text x="72" y="0" fill="#565f89">:</text>
    <text x="82" y="0" font-weight="700" fill="#22d3ee">~</text>
    <text x="93" y="0" fill="#565f89">$</text>
    <text x="110" y="0" fill="#e6edf3">./motd --banner</text>
  </g>

  <!-- ASCII Art Block: Ali Ozdas (Exact 67-char rows, left-anchored at x=194) -->
  <g transform="translate(194, 132)" filter="url(#asciiGlow)" style="white-space: pre;" font-family="Consolas, 'Courier New', monospace" font-size="22" font-weight="700" fill="url(#asciiGrad)" text-anchor="start">
    <text x="0" y="0">&#160;█████╗&#160;&#160;██╗&#160;██╗&#160;&#160;&#160;&#160;&#160;&#160;&#160;██████╗&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;██╗&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;</text>
    <text x="0" y="22">██╔══██╗&#160;██║&#160;╚═╝&#160;&#160;&#160;&#160;&#160;&#160;██╔═══██╗&#160;███████╗&#160;&#160;&#160;&#160;&#160;&#160;██║&#160;&#160;█████╗&#160;&#160;███████╗</text>
    <text x="0" y="44">██║&#160;&#160;██║&#160;██║&#160;██╗&#160;&#160;&#160;&#160;&#160;&#160;██║&#160;&#160;&#160;██║&#160;╚══███╔╝&#160;&#160;██████║&#160;&#160;╚═══██╗&#160;██╔════╝</text>
    <text x="0" y="66">███████║&#160;██║&#160;██║&#160;&#160;&#160;&#160;&#160;&#160;██║&#160;&#160;&#160;██║&#160;&#160;&#160;███╔╝&#160;&#160;██╔══██║&#160;&#160;██████║&#160;███████╗</text>
    <text x="0" y="88">██║&#160;&#160;██║&#160;██║&#160;██║&#160;&#160;&#160;&#160;&#160;&#160;██║&#160;&#160;&#160;██║&#160;&#160;███╔╝&#160;&#160;&#160;██║&#160;&#160;██║&#160;██╔══██║&#160;╚════██║</text>
    <text x="0" y="110">██║&#160;&#160;██║&#160;██║&#160;██║&#160;&#160;&#160;&#160;&#160;&#160;╚██████╔╝&#160;███████╗&#160;╚██████║&#160;╚██████║&#160;███████║</text>
    <text x="0" y="132">╚═╝&#160;&#160;╚═╝&#160;╚═╝&#160;╚═╝&#160;&#160;&#160;&#160;&#160;&#160;&#160;╚═════╝&#160;&#160;╚══════╝&#160;&#160;╚═════╝&#160;&#160;╚═════╝&#160;╚══════╝</text>
  </g>

  <!-- Divider & Bottom Tagline + Cursor -->
  <line x1="56" y1="292" x2="1144" y2="292" stroke="#292e42" stroke-width="1" stroke-dasharray="4 4"/>

  <g transform="translate(56, 324)" font-family="Consolas, 'Courier New', monospace">
    <text x="0" y="0" font-size="17" font-weight="800" fill="#22d3ee">»</text>
    <text x="22" y="0" font-size="17" font-weight="800" fill="#e2e8f0" stroke="#e2e8f0" stroke-width="0.35" style="paint-order: stroke fill;">Computer Engineer  |  Full-Stack Systems  |  Applied AI  |  Open-Source First</text>

    <text x="0" y="30" font-size="15" font-weight="700" fill="#22c55e">ali@kali:~$</text>
    <text x="108" y="30" font-size="15" font-weight="600" fill="#22d3ee">echo</text>
    <text x="152" y="30" font-size="15" font-weight="600" fill="#e6edf3">"Reality is an illusion, perception is everything."</text>
    <rect x="612" y="17" width="9" height="16" fill="#22c55e">
      <animate attributeName="opacity" values="1;0;1" dur="1.1s" repeatCount="indefinite"/>
    </rect>
  </g>
</svg>
