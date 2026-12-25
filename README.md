<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=7F1D1D&height=170&section=header&text=Ragini%20V%20S&fontSize=50&fontColor=F5E6E8&animation=fadeIn&fontAlignY=38" alt="Ragini V S" width="100%" />
  <br />
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=2600&pause=4000&color=B91C1C&center=true&vCenter=true&width=480&height=36&lines=Declare+variables%2C+not+war.+%F0%9F%8C%B9" alt="Declare variables, not war. 🌹" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Cybersecurity-7F1D1D?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Software%20Development-5C1212?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Intelligent%20Systems-7F1D1D?style=flat-square&logoColor=white" />
</div>

<br />

<div align="center">
  <a href="https://github.com/inigar23">
    <img src="https://img.shields.io/badge/GitHub-1C1917?style=flat-square&logo=github&logoColor=DC2626" />
  </a>
  <a href="https://www.linkedin.com/in/raginivs23">
    <img src="https://img.shields.io/badge/LinkedIn-7F1D1D?style=flat-square&logo=linkedin&logoColor=white" />
  </a>
</div>

---

### About Me

- Computer and Communication Engineering (CCE) undergraduate at **Amrita Vishwa Vidyapeetham**.
- Exploring **cybersecurity**—analyzing system failure modes, attack surfaces, and defensive engineering.
- Building modular software and network tooling from first principles in **Python** and **C**.
- Studying **AI & intelligent systems** with a focus on practical applications and hardware–software integration.
- Focused on clean architecture, methodical debugging, and reliable systems engineering.

---

### Tech Stack

<div align="center">

**Languages**

<img src="https://img.shields.io/badge/C-1C1917?style=flat-square&logo=c&logoColor=DC2626" />
<img src="https://img.shields.io/badge/Python-7F1D1D?style=flat-square&logo=python&logoColor=white" />

**Tools & Platforms**

<img src="https://img.shields.io/badge/Linux-1C1917?style=flat-square&logo=linux&logoColor=DC2626" />
<img src="https://img.shields.io/badge/VS%20Code-7F1D1D?style=flat-square&logo=visualstudiocode&logoColor=white" />
<img src="https://img.shields.io/badge/Git-1C1917?style=flat-square&logo=git&logoColor=DC2626" />
<img src="https://img.shields.io/badge/GitHub-7F1D1D?style=flat-square&logo=github&logoColor=white" />
<img src="https://img.shields.io/badge/Arduino-1C1917?style=flat-square&logo=arduino&logoColor=DC2626" />

</div>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <div align="center">
        <h4><a href="https://github.com/inigar23">PHANTOM</a></h4>
        <img src="https://img.shields.io/badge/Python-7F1D1D?style=flat-square" />
        <img src="https://img.shields.io/badge/Cybersecurity-5C1212?style=flat-square" />
        <img src="https://img.shields.io/badge/In%20Progress-1C1917?style=flat-square" />
      </div>
      <br />
      <strong>Overview</strong><br />
      An Attack Surface Intelligence &amp; Vulnerability Assessment Platform built from first principles to discover, analyze, investigate, and secure authorized systems.
      <br /><br />
      <strong>How It Works</strong>
      <ul>
        <li>Built from the wire up using raw Python TCP sockets before layering higher-level tooling.</li>
        <li>Probes authorized hosts (<code>127.0.0.1</code> / lab scopes) to map open ports and exposed services.</li>
        <li>Designed with strict scope guardrails, exception handling, and modular architecture.</li>
        <li>Actively evolving through service fingerprinting, CVE intelligence, risk scoring, and attack maps.</li>
      </ul>
      <strong>Technical Concepts</strong><br />
      <code>Python</code> • <code>TCP/IP &amp; Sockets</code> • <code>Reconnaissance</code> • <code>Security Engineering</code>
    </td>
    <td width="50%" valign="top">
      <div align="center">
        <h4><a href="https://github.com/inigar23">Indoor Localisation</a></h4>
        <img src="https://img.shields.io/badge/Python-7F1D1D?style=flat-square" />
        <img src="https://img.shields.io/badge/Positioning-5C1212?style=flat-square" />
      </div>
      <br />
      <strong>Overview</strong><br />
      A Python-based simulation that explores indoor device positioning using distances from multiple reference anchors.
      <br /><br />
      <strong>How It Works</strong>
      <ul>
        <li>Models reference anchors at known positions within an indoor environment.</li>
        <li>Uses distances between a device and multiple anchors as inputs for position estimation.</li>
        <li>Applies the principles of trilateration to estimate the device's coordinates.</li>
        <li>Provides a simulation environment for exploring indoor positioning and localisation accuracy.</li>
      </ul>
      <strong>Technical Concepts</strong><br />
      <code>Python</code> • <code>Trilateration</code> • <code>Coordinate Geometry</code> • <code>Position Estimation</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <div align="center">
        <h4>VibeGuard</h4>
        <img src="https://img.shields.io/badge/Python-7F1D1D?style=flat-square" />
        <img src="https://img.shields.io/badge/AI%20Safety-5C1212?style=flat-square" />
        <img src="https://img.shields.io/badge/In%20Progress-1C1917?style=flat-square" />
      </div>
      <br />
      <strong>Overview</strong><br />
      A local-first deterministic guardrails, MCP security proxy, and FinOps control plane for AI coding agents—built collaboratively at Intel IoT Club to enforce safety and cost limits without rewriting the agent.
      <br /><br />
      <strong>How It Works</strong>
      <ul>
        <li>Evaluates tool calls with a fail-closed YAML policy engine (<code>Allow</code>, <code>Detect</code>, <code>Hold</code>, <code>Block</code>), Bash/SQL AST inspection, and path canonicalization.</li>
        <li>Runs a FastAPI + SQLite (WAL) daemon with two-phase token/USD budget reservations, loop circuit breakers, and SHA-256 single-use approval locks.</li>
        <li>Streams live decisions over SSE to a Next.js operator dashboard and Discord approval bot with dual-boundary secret redaction.</li>
        <li>Integrates ephemeral <code>--network=none</code> Docker sandboxing and automatic Git checkpoints for one-click rollback.</li>
      </ul>
      <strong>Technical Concepts</strong><br />
      <code>Python</code> • <code>FastAPI</code> • <code>SQLite</code> • <code>Docker</code> • <code>Next.js</code> • <code>AI Agent Safety</code>
    </td>
    <td width="50%" valign="top">
      <div align="center">
        <h4>EquiBreak (GHCI 27 Hackathon)</h4>
        <img src="https://img.shields.io/badge/Python-7F1D1D?style=flat-square" />
        <img src="https://img.shields.io/badge/GHCI%2027-5C1212?style=flat-square" />
        <img src="https://img.shields.io/badge/In%20Progress-1C1917?style=flat-square" />
      </div>
      <br />
      <strong>Overview</strong><br />
      An adaptive AI stress-testing, red-teaming, and safety-patching platform built for the <strong>AnitaB.org India GHCI 27 Hackathon</strong> (<em>Break the Machine</em>) to evaluate high-stakes GenAI across healthcare, education, recruitment, and public welfare.
      <br /><br />
      <strong>How It Works</strong>
      <ul>
        <li><strong>Trickster</strong> generates intersectional demographic swaps, Hinglish/code-mixed prompts, and adversarial context manipulations (expanding to regional languages).</li>
        <li><strong>Detective</strong> uses deterministic MCP verification tools for URL checks, math validation, and fact-checking.</li>
        <li><strong>Detector</strong> runs paired trials across six metrics: DFR, ADR, FCR, SBR, Context Sensitivity, and Over-Refusal Rate.</li>
        <li><strong>Mechanic</strong> synthesizes failure-driven safety prompt patches and re-runs failed tests for before-vs.-after scorecards.</li>
      </ul>
      <strong>Technical Concepts</strong><br />
      <code>Python</code> • <code>FastAPI</code> • <code>MCP</code> • <code>React</code> • <code>AI Red-Teaming</code> • <code>LLM Evaluation</code>
    </td>
  </tr>
</table>

---

### Certifications

<div align="center">
  <img src="https://img.shields.io/badge/NPTEL-Python%20for%20Data%20Science-7F1D1D?style=flat-square" />
  <img src="https://img.shields.io/badge/Google-Cybersecurity%20Certificate-5C1212?style=flat-square&logo=google&logoColor=white" />
</div>

---

### Focus Areas

<div align="center">
  <img src="https://img.shields.io/badge/Cybersecurity-7F1D1D?style=flat-square" />
  <img src="https://img.shields.io/badge/Network%20Security-5C1212?style=flat-square" />
  <img src="https://img.shields.io/badge/Software%20Development-7F1D1D?style=flat-square" />
  <img src="https://img.shields.io/badge/AI%20%26%20Intelligent%20Systems-5C1212?style=flat-square" />
  <img src="https://img.shields.io/badge/Embedded%20Systems-7F1D1D?style=flat-square" />
</div>

---

### GitHub Analytics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=inigar23&show_icons=true&bg_color=0d1117&title_color=dc2626&icon_color=991b1b&text_color=d1d5db&border_color=450a0a&hide_border=false" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=inigar23&layout=compact&bg_color=0d1117&title_color=dc2626&text_color=d1d5db&border_color=450a0a&hide_border=false" height="165" />
</div>
