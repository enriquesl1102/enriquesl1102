<!-- ============================================================
     GitHub profile README — enriquesl1102
     Pegar en: github.com/enriquesl1102/enriquesl1102/README.md (sustituye el contenido entero)
     ============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0e4d64,100:00b4d8&height=180&section=header&text=Quique%20Sanz%20L%C3%B3pez&fontSize=42&fontColor=ffffff&fontAlignY=35&desc=Embedded%20%C2%B7%20Real-Time%20%C2%B7%20IoT%20%C2%B7%20Edge%20AI&descSize=16&descAlignY=58" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=00B4D8&center=true&vCenter=true&width=720&lines=Electronic+Engineer+%C2%B7+Embedded+Systems;Bare-metal+%E2%86%92+RTOS+%E2%86%92+Hypervisors;RISC-V+%C2%B7+ESP32+%C2%B7+FreeRTOS+%C2%B7+Zephyr;Making+hardware+talk+to+each+other" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/enrique-sanz-l%C3%B3pez-2423a8346/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://enriquesl1102.github.io/PortfolioPersonalRPG/"><img src="https://img.shields.io/badge/Portfolio-00B4D8?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=enriquesl1102&style=for-the-badge&color=0e4d64&label=PROFILE+VIEWS"/>

</div>

---

### `$ whoami`

```c
typedef struct {
    const char *name;
    const char *location;
    const char *role;
    const char *degree;
    const char *focus[4];
    const char *languages[2];
} engineer_t;

static const engineer_t quique = {
    .name      = "Quique Sanz López",
    .location  = "Valencia, Spain",
    .role      = "Software Developer @ Ainia — Computer Vision & Remote Sensing",
    .degree    = "B.Eng. Electronic Engineering — Embedded Systems Computing",
    .focus     = { "Embedded C", "RTOS", "IoT", "Edge AI" },
    .languages = { "Spanish (native)", "English (B2 Cambridge)" },
};
```

- 🔬 **TFG:** dynamic **DMA protection on RISC-V** systems partitioned with the **XtratuM hypervisor** — developed at **FentISS** inside the EU **ISOLDE** project.
- 🛰️ **Now:** building tooling for **hyperspectral imaging, drones and remote sensing** at Ainia.
- 🎯 **Heading to:** safety-critical & real-time embedded — FreeRTOS, **Zephyr**, Ada/SPARK, mixed-criticality.
- 🐧 Daily driver: **CachyOS + Hyprland**. Yes, I rice my desktop.

---

### 🧩 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### ⚡ [DomusAI](https://github.com/enriquesl1102/DomusAI_Hardware)
AI-powered **energy monitoring** for homes, workshops and factories.
- ESP32 firmware (PlatformIO) reading **PZEM-004T v3.0** current clamps
- Telemetry over **MQTT** → MySQL
- AI model detects anomalies & consumption patterns and emails reports

`C++` `ESP32` `MQTT` `MySQL` `AI`

</td>
<td width="50%" valign="top">

#### 🛡️ DMA protection on RISC-V · XtratuM
Bachelor's thesis at **FentISS** (EU ISOLDE project).
- C code running inside hypervisor **partitions**
- Hypervisor config via **XML**, internal tuning for the prototype
- Builds with Makefile, debugging with **GDB**

`C` `RISC-V` `XtratuM` `Hypervisor` `GDB`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚁 Drone ↔ multispectral camera bridge
**DJI Matrice 400 + Raspberry Pi + PSDK** integration injecting drone GPS into a **MicaSense** camera via **NMEA over UART**.

`C/C++` `DJI PSDK` `UART` `NMEA` `Raspberry Pi`

</td>
<td width="50%" valign="top">

#### 🌈 Hyperspectral pipeline
Processed **~60,000** hyperspectral TIFFs from a Cubert Ultris X20P for Pix4Dmapper — fixed 12-bit-in-uint16 "black images" and preserved GPS geolocation.

`Python` `NumPy` `TIFF` `Photogrammetry`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🤖 [Robot on Cora Z7](https://github.com/enriquesl1102/Robot_Cora_Z7_STR)
Real-time robot control on a **Digilent Cora Z7** (Zynq-7000: ARM + FPGA), built for the *Real-Time Systems* course with the Xilinx toolchain.

`C` `Zynq-7000` `FPGA` `Vitis` `Tcl`

</td>
<td width="50%" valign="top">

#### 🖼️ [PythonVisualUI](https://github.com/enriquesl1102/RegionOfInterest-ROI-_Selector)
Desktop app to view and annotate images: ROI selection by drag, cursor-centred zoom and pan, OpenCV processing.

`Python` `PySide6` `OpenCV`

</td>
</tr>
</table>

<details>
<summary><b>➕ More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [Portfolio Adventure](https://enriquesl1102.github.io/PortfolioPersonalRPG/) | Retro-console interactive portfolio ([code](https://github.com/enriquesl1102/PortfolioPersonalRPG)) | React · Vite · Framer Motion |
| [AppDomusAI](https://github.com/enriquesl1102/AppDomusAI) | Software side of DomusAI | Python |
| [EmailSenderCS](https://github.com/enriquesl1102/EmailSenderCS) | Email notification system | C# · ASP.NET Core |
| Cormarí web app | Full-stack app for a coffee & brunch spot | React · Vite · FastAPI · PostgreSQL |
| OpenCV tracker | Webcam tracker with Kalman filter & HSV detection | Python · OpenCV |
| CopyFileMap | Multithreaded stateful file-copy utility | C++17 · JSON |

</details>

---

### 🛠️ Tech stack

**Embedded & low level**
<p>
<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Ada-02f88c?style=flat-square&logo=ada&logoColor=black"/>
<img src="https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white"/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/FreeRTOS-5BA829?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/Zephyr-7929D2?style=flat-square&logo=zephyrproject&logoColor=white"/>
<img src="https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white"/>
<img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white"/>
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white"/>
<img src="https://img.shields.io/badge/GDB-A42E2B?style=flat-square&logo=gnu&logoColor=white"/>
<img src="https://img.shields.io/badge/Make-427819?style=flat-square&logo=cmake&logoColor=white"/>
</p>

**Vision, data & AI**
<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white"/>
</p>

**Software & tools**
<p>
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white"/>
</p>

---

### 🗺️ 2026 → 2027 roadmap

```text
[####################] Electronic Engineering degree          ✔ done
[####################] Hypervisor / RISC-V thesis (FentISS)   ✔ done
[##########----------] Nordic Dev Academy (nRF / BLE)          in progress
[######--------------] Zephyr RTOS certification               in progress
[###-----------------] Robot swarm on RTOS + voice commands    building 🔨
[--------------------] Mixed-criticality project in Ada/SPARK next
[--------------------] FPGA / VHDL                             later
```

---

### 📊 Stats

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=enriquesl1102&theme=tokyonight" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=enriquesl1102&theme=tokyonight" width="49%"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=enriquesl1102&theme=tokyonight" width="49%"/>

</div>

---

<div align="center">

**💬 Open to talk about embedded, RTOS, IoT and real-time systems — feel free to reach out.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0e4d64,100:0d1117&height=110&section=footer" width="100%"/>

</div>
