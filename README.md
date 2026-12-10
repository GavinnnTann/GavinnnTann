<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=58A6FF&center=true&vCenter=true&width=500&lines=Hi%2C+I+am+Gavin+%F0%9F%91%8B;Electrical+%26+Electronics+Engineer;Co-Founder+%40+NexSwap;Altium+Global+Scholar+2026;Building+AI-Native+EDA+Tools;Hardware+%C3%97+Software+%C3%97+Data)](https://git.io/typing-svg)

**Engineering Product Development · SUTD · Singapore**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-gavinnn--tan-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/gavinnn-tan)
[![GitHub](https://img.shields.io/badge/GitHub-GavinnnTann-181717?style=flat&logo=github)](https://github.com/GavinnnTann)

![Profile Views](https://komarev.com/ghpvc/?username=GavinnnTann&color=58A6FF&style=flat)

</div>

---

## 👋 About Me

<div align="center">

<img src="https://gitlevel.vercel.app/api/card?username=gavinnntann&theme=volt" align="middle" alt="GitLevel"/>
&nbsp;&nbsp;
<a href="https://github.com/GavinnnTann/esp32-claude"><img src="assets/crab-hi.gif" width="150" align="middle" alt="A crab waving hello"/></a>

</div>

I started in electronics before I ever wrote a line of code. My foundations were built at Ngee Ann Polytechnic studying Aerospace Electronics, where I developed a grounding in avionics instrumentation and embedded systems. That led to three years as an electronics engineer at Flexlink Engineers — doing failure analysis on embedded systems, authoring technical manuals in projects, and overseeing military-grade product lifecycles from initial concept through production.

Coming into SUTD, I brought that industry background into academic projects, and went on to become a Singapore Industry Scholar with SBS Transit. Along the way I co-founded **NexSwap**, a wearable smart tag for event networking, and took it from prototype to a paying enterprise client.

Lately I've been building **AI-native EDA tooling**: harnesses that let coding agents drive Altium, Vivado and Cadence, and prove each result with the tools' own checks — netlist audits, DRC, LVS and timing.

My projects span PCB design, power electronics, FPGA and ASIC flows, IoT systems, and full-stack dashboards.

---

## 💼 Experience

**Co-Founder** · [NexSwap](https://github.com/GavinnnTann/nexswap-v3) · *Jul 2024 – Present*<br>
Wearable smart tags for event networking. Raised ~S$50K in non-dilutive funding (MIT15K 1st Runner-Up, Youth Action Challenge S6, SUTD-BabyShark, HK Techathon) and secured CapitaLand as a paying enterprise client, with 120 tags deployed at a live MICE event. Lead product vision across hardware and firmware.

**Bus Engineer (Intern)** · SBS Transit · *Sep–Dec 2025, May–Sep 2026*<br>
Redesigned the Work Order classification framework for the bus fleet's maintenance system, cutting its categories by 90% to enable downstream AI/ML. Built Python tooling to migrate and validate legacy Work Orders, secured management endorsement for enterprise-wide adoption, and led the deployment.

**Electronics Engineer** · Flexlink Engineers · *Feb 2021 – Jul 2024*<br>
Took military-grade electronics from concept and schematic capture through prototyping, testing and production release in Altium. Redesigned legacy hardware to extend product life, and traced embedded faults to root cause across hardware and firmware.

---

## ⭐ Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔌 jlc2altium</h3>
      <a href="https://github.com/GavinnnTann/jlc2altium">jlc2altium</a>
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/Altium-A5915F?style=flat"/>
      <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white"/>
      <img src="https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white"/>
      <br><br>
      <em>From JLCPCB part to fab order, driven by an AI agent. Builds Altium libraries with 3D models from LCSC codes, captures ERC-clean schematics from a short Python spec and audits Altium's netlist pin by pin, then packages Gerbers, BOM and CPL and pre-checks them against JLC's DFM limits.</em>
    </td>
    <td width="50%" valign="top">
      <h3>⚒️ VivadoForge</h3>
      <a href="https://github.com/GavinnnTann/VivadoForge">VivadoForge</a>
      <br><br>
      <img src="https://img.shields.io/badge/Verilog-FF6B6B?style=flat"/>
      <img src="https://img.shields.io/badge/Vivado-FF0000?style=flat&logo=amd&logoColor=white"/>
      <img src="https://img.shields.io/badge/Tcl-4E79A7?style=flat"/>
      <img src="https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white"/>
      <br><br>
      <em>AI-native template for AMD Vivado FPGA projects. One CLI runs check, sim, build and program in batch, catches bad pins against the vendor's master XDC before Vivado starts, and ships tested UART, SPI and FIFO modules with self-checking testbenches. Supports five Digilent boards, and asks before an agent touches hardware.</em>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔬 cadence2vscode</h3>
      <a href="https://github.com/GavinnnTann/cadence2vscode">cadence2vscode</a>
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/Cadence-E4002B?style=flat"/>
      <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white"/>
      <img src="https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white"/>
      <br><br>
      <em>Describe a digital block in plain language and Claude Code or Codex takes it from RTL to an LVS-clean, extracted layout. Drives Xcelium, Genus, Innovus, Virtuoso, PVS, Quantus and Spectre on a remote server over SSH, and passes a stage only on the tools' own evidence: positive slack, LVS MATCH, clean DRC.</em>
    </td>
    <td width="50%" valign="top">
      <h3>🌳 EcoRig</h3>
      <a href="https://github.com/GavinnnTann/EcoRig">EcoRig</a>
      <br><br>
      <img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=flat&logo=espressif&logoColor=white"/>
      <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white"/>
      <img src="https://img.shields.io/badge/Mechanical%20Design-6C757D?style=flat"/>
      <br><br>
      <em>Ground-based arboreal camera servicing rig eliminating tree climbing. Non-backdrivable worm-gear pan–tilt, adaptive growth strap, magnetic docking. 93.75% reduction in climbs. Field-tested with NParks Singapore.</em>
    </td>
  </tr>
</table>

---

## 📄 Publications

**Programmable Anomaly Detector System: An Embedded, Real-Time IoT Acoustic Fault Detection using Hybrid FFT, CNN Autoencoder on a Resource Constrained FPGA**

Tee Hui Teo, **Gavin Tan**, Wesley Teo, Haneeshwar Reddy, Keming Su · SUTD &nbsp;|&nbsp; Eric Aleong · University of Waterloo

[![SSRN](https://img.shields.io/badge/SSRN-6801741-2D6DA5?style=flat&logo=academia&logoColor=white)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6801741)
[![Code](https://img.shields.io/badge/Code-CNN--FPGA--Audio--Failure--Analyzer-181717?style=flat&logo=github)](https://github.com/GavinnnTann/CNN-FPGA-Audio-Failure-Analyzer)

---

## 🏆 Awards & Scholarships

- 🏅 **Altium Global Scholar** · 2026
- 🏅 **Würth Elektronik Project Award** · 2026
- 🎓 **Singapore Industry Scholarship** (SBS Transit) · 2024
- 🥈 **MIT15K, 1st Runner-Up** · NexSwap
- 🏆 **Best Product Demo Award** · SUTD 30.007 Engineering Design Innovation
- 🏆 **People's Choice Award** · EPD-STEng 3D Challenge

---

## 🛠️ Tech Stack

**Languages**

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-FF6B6B?style=flat)
![Tcl](https://img.shields.io/badge/Tcl-4E79A7?style=flat)

**Hardware & Embedded**

![Altium](https://img.shields.io/badge/Altium-A5915F?style=flat)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![Nordic](https://img.shields.io/badge/Nordic%20nRF-00A9CE?style=flat&logo=nordicsemiconductor&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat&logo=platformio&logoColor=white)
![Vivado](https://img.shields.io/badge/Vivado-FF0000?style=flat&logo=amd&logoColor=white)
![Cadence](https://img.shields.io/badge/Cadence-E4002B?style=flat)
![LTSpice](https://img.shields.io/badge/LTSpice-8A0000?style=flat)
![BLE](https://img.shields.io/badge/BLE-0082FC?style=flat&logo=bluetooth&logoColor=white)
![LoRa](https://img.shields.io/badge/LoRa-00B388?style=flat)

**AI & ML Tooling**

![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=flat&logo=githubcopilot&logoColor=white)
![hls4ml](https://img.shields.io/badge/hls4ml-4B8BBE?style=flat)

**Backend & Cloud**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

**Tools & Design**

![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)
![Fusion 360](https://img.shields.io/badge/Fusion%20360-FF6B00?style=flat&logo=autodesk&logoColor=white)
![Rhino](https://img.shields.io/badge/Rhino-801010?style=flat&logo=rhinoceros&logoColor=white)
![Keysight](https://img.shields.io/badge/Keysight%20PDN-00A4E4?style=flat)

---

## 📊 GitHub Stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GavinnnTann/GavinnnTann/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GavinnnTann/GavinnnTann/output/github-contribution-grid-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/GavinnnTann/GavinnnTann/output/github-contribution-grid-snake-dark.svg" />
</picture>

</div>

---

## 🎓 Education

**B.Eng Engineering Product Development (Electrical Engineering)** — SUTD · 2023–2027

**Diploma in Aerospace Electronics** — Ngee Ann Polytechnic · 2018–2021

---

<div align="center">

*"Every problem has a solution waiting to be found. If tomorrow got problem, tomorrow then say."*

</div>
