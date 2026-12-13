---
title: "Computer Graphics & Multimedia — Complete End-Sem Mastery Guide"
aliases: [CG EndSem Guide, Computer Graphics & Multimedia Notes]
tags: [computer-graphics, multimedia, bresenham, dda, transformations, clipping, compression, huffman, jpeg, mpeg, animation, rendering, end-sem]
created: 2026-12-13
target_study_time: "3.5 Hours"
status: complete
---

# Computer Graphics & Multimedia — Complete End-Sem Mastery Guide

> [!abstract] Designed for a Focused 3.5-Hour End-Sem Master Sprint
> Everything required to score **90%+ in tomorrow's Computer Graphics & Multimedia End-Semester Exam** is bundled in this single self-contained file: **first-principles derivations, exact university-style step-by-step numericals, pixel/matrix tables, Mermaid architecture flows, custom diagrams, shortcomings/trade-offs, and a 25-question Rapid-Fire Exam Bank with full worked solutions.**

## Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan

| Unit | Core Syllabus Topics | Direct Quick-Jump Links | Sprint Time |
|---|---|---|---|
| **Unit I** | Pixels, Frame Buffer, CRT (`Beam Penetration` vs `Shadow Mask`), Raster vs Random Scan, **GKS**, Printers, Plotters, Scanners, **DDA Line**, **Bresenham Line**, **Bresenham/Midpoint Circle**, Ellipse & Polygon Fill | [[#Unit I - Graphics Hardware, Standards & Scan-Conversion Algorithms\|Unit I]], [[#1.2 Display Technologies: CRT, Raster vs. Random Scan & Color CRTs\|CRT]], [[#1.3 GKS (Graphical Kernel System)\|GKS]], [[#1.5 DDA (Digital Differential Analyzer) Line Drawing Algorithm\|DDA]], [[#1.6 Bresenham’s Line Drawing Algorithm\|Bresenham Line]], [[#1.7 Bresenham’s & Midpoint Circle Drawing Algorithm\|Circle Algo]] | **50 mins** |
| **Unit II** | Homogeneous Coordinates, 2D Translation/Rotation/Scaling/Reflection/Shear, **Composite Pivot Transforms**, Viewing Pipeline, **Window-to-Viewport**, Point Clipping, **Cohen-Sutherland Line**, Liang-Barsky, **Sutherland-Hodgman Polygon Clipping**, 3D/HSR Primer | [[#Unit II - 2D Transformations, Viewing Pipeline & Clipping\|Unit II]], [[#2.2 Basic 2D Transformations: Translation, Rotation, Scaling, Reflection & Shear\|2D Transforms]], [[#2.3 Composite Transformations & Fixed-Point Transforms\|Composite Matrices]], [[#2.4 2D Viewing Pipeline & Window-to-Viewport Transformation\|Window-Viewport]], [[#2.5 Point Clipping & Cohen-Sutherland Line Clipping\|Line Clipping]], [[#2.6 Polygon Clipping: Sutherland-Hodgman & Weiler-Atherton\|Polygon Clipping]] | **50 mins** |
| **Unit III** | Multimedia 5 Elements, Properties & Applications, Color Models (`RGB/CMYK/YCbCr`), **RAID Storage (0–10 + Numericals)**, **Digital Audio (Nyquist + Size Numericals) & MIDI**, **Raster vs Vector**, Image & Audio File Formats | [[#Unit III - Multimedia Systems, RAID, Audio/MIDI & File Formats\|Unit III]], [[#3.2 RAID Storage Technology (Levels 0, 1, 2, 3, 4, 5, 6 & 10)\|RAID]], [[#3.3 Digital Audio (Nyquist Theorem) & MIDI Architecture\|Audio & MIDI]], [[#3.4 Raster Graphics vs. Vector Graphics\|Raster vs Vector]], [[#3.5 Image & Audio File Formats (Comprehensive Exam Matrix)\|File Formats]] | **40 mins** |
| **Unit IV** | Lossless vs Lossy Redundancies, **RLE (+ Numerical)**, **Static Huffman (+ Entropy/Efficiency)**, **Dynamic/Adaptive Huffman (FGK)**, **Arithmetic Coding (+ Interval Numerical)**, **JPEG (DCT/Quantization/Zigzag)**, **MPEG (I/P/B Frames & GOP)** | [[#Unit IV - Data, Image & Video Compression Techniques\|Unit IV]], [[#4.2 Run Length Encoding (RLE)\|RLE]], [[#4.3 Static Huffman Coding\|Static Huffman]], [[#4.4 Dynamic (Adaptive) Huffman Coding (FGK Algorithm)\|Dynamic Huffman]], [[#4.5 Arithmetic Coding\|Arithmetic Coding]], [[#4.6 JPEG Image Compression Standard\|JPEG]], [[#4.7 MPEG Video Compression Standard\|MPEG]] | **55 mins** |
| **Unit V** | **Multimedia Authoring Tools** (Card/Icon/Time paradigms), Frame Rates & Animation Principles, **Keyframe Animation**, **Tweening (`LERP` + Ease/Morphing)**, **Path Animation**, **Skeleton Animation (`FK` vs `IK`)**, **Timeline**, **Types of Rendering** (`Flat/Gouraud/Phong`, Ray Tracing, Radiosity, Z-Buffer) | [[#Unit V - Multimedia Authoring Tools, Animation & Rendering\|Unit V]], [[#5.1 Multimedia Authoring Tools & Paradigms\|Authoring Tools]], [[#5.2 Animation Mechanics: Keyframes, Tweening, Path, Skeleton & Timeline\|Animation & FK/IK]], [[#5.3 Types of Rendering: Real-Time, Surface Shading, Ray Tracing & Radiosity\|Rendering]] | **25 mins** |
| **Unit VI** | **Master Formula Cheat Sheet** + Side-by-Side Comparison Tables + **25 High-Yield Solved Exam Questions (Theory + Numericals)** | [[#Unit VI - Master Formula Cheat Sheet & Exam Sprint Drills\|Formula Sheet]], [[#6.2 25 High-Yield Exam Practice Questions (Solved End-Sem Bank)\|25 Exam Questions]] | **20 mins** |

> [!tip] Your 3.5-Hour Execution Strategy (Total = 240 mins max including breaks)
> 1. **Hour 1 (`0:00 – 0:50`):** Read Unit I theory once, then **write by hand** 1 DDA table, 1 Bresenham Line `(20,10)->(30,18)` table, and 1 Circle `r=8` table without peeking.
> 2. **Hour 2 (`0:55 – 1:45`):** Memorize the 5 Homogeneous $3 \times 3$ matrices, practice **1 Pivot Rotation**, **1 Window-to-Viewport**, **1 Cohen-Sutherland `TBRL` numerical**, and **1 Sutherland-Hodgman polygon trace**.
> 3. **Hour 3 (`1:50 – 2:50`):** Lock in **RAID (`N, N/2, N-1, N-2`)**, **Audio size formula**, **Static + Dynamic Huffman**, **Arithmetic interval narrowing**, **JPEG 6-step pipeline**, and **MPEG `I/P/B` display vs transmission order**.
> 4. **Last 40 Mins (`2:55 – 3:35`):** Skim Unit V (**Authoring paradigms + FK/IK + Flat/Gouraud/Phong**) and drill the **Unit VI Formula Sheet & Top 12 Numericals**.

---

# Unit I - Graphics Hardware, Standards & Scan-Conversion Algorithms

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 1.1 Foundational Basics: Pixels, Resolution, Aspect Ratio & Frame Buffer

Before touching CRT guns or line algorithms, examiners expect razor-sharp definitions of the building blocks of raster displays:

| Fundamental Term                       | Exact Definition & Exam Formula                                                                                                                                                                                                                                                                         | Example / Real-World Number                                                                                                                             |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pixel (Picture Element)**            | The smallest addressable rectangular/square dot on a raster screen capable of holding an independent intensity/color value.                                                                                                                                                                             | A $1920 \times 1080$ monitor holds $2,073,600$ pixels ($\approx 2.07\text{ MP}$).                                                                       |
| **Spatial Resolution**                 | Total grid dimensions ($\text{Width } W \times \text{Height } H$ pixels), OR dots per square inch (`DPI`/`PPI`) distinguishing closely spaced lines.                                                                                                                                                    | Full HD = $1920 \times 1080$; Print standard = $300\text{ DPI}$.                                                                                        |
| **Color / Bit Depth (`bpp`)**          | Number of bits assigned per pixel in the **Frame Buffer**. $b$ bits represent $2^b$ distinct shades/colors.                                                                                                                                                                                             | `1 bpp` = monochrome (B&W); `8 bpp` = $256$ colors; **`24 bpp` (True Color)** = $2^{24} = 16.77\text{M}$ colors.                                        |
| **Aspect Ratio**                       | Ratio of horizontal width to vertical height (pixels or physical dimensions): $\text{AR} = W : H$.                                                                                                                                                                                                      | Classic CRT = **`4:3`**; Widescreen HD = **`16:9`**; Cinema = `21:9`.                                                                                   |
| **Frame Buffer (Refresh Buffer)**      | Dedicated high-speed Video RAM (`VRAM`) storing pixel intensity/color bits for the entire screen so the display controller can scan it continuously.                                                                                                                                                    | **Size formula:** $\text{Size (Bytes)} = \frac{W \times H \times bpp}{8}$.                                                                              |
| **Persistence**                        | Time (in ms) it takes for excited CRT phosphor light output to decay to **$10\%$** (`1/10th`) of its original brightness after the electron beam moves away.                                                                                                                                            | High persistence = good for static text/oscilloscopes (less flicker); Low persistence = essential for fast-moving video/animation (prevents ghosting!). |
| **Refresh Rate**                       | Number of times per second the entire screen is redrawn to beat human flicker fusion ($\ge 60\text{ Hz}$).                                                                                                                                                                                              | Standard `60 Hz` (`1 frame every 16.67 ms`); Gaming `144 Hz`.                                                                                           |
| **Scan Conversion (Rasterization)**    | Converting continuous mathematical descriptions (lines, circles, polygons) into discrete pixel coordinates `(x, y)` inside the frame buffer.                                                                                                                                                            | DDA, Bresenham Line, Midpoint Circle.                                                                                                                   |
| **Horizontal & Vertical Retrace**      | **Horizontal Retrace:** Electron beam snaps back from right edge of row $y$ to left edge of row $y+1$ (beam turned OFF = *blanking*). **Vertical Retrace:** Beam returns from bottom-right corner back to top-left corner `(0,0)` to start the next frame.                                              | Happens every single scanline (`H-retrace`) and every frame (`V-retrace`).                                                                              |
| **Interlaced vs. Progressive Scan**    | **Non-Interlaced (Progressive):** Draws rows $1, 2, 3, 4 \dots$ sequentially every refresh. **Interlaced:** Splits each frame into **2 fields** — first odd rows ($1,3,5\dots$), then even rows ($2,4,6\dots$) — doubling perceived refresh rate (`30 fps` looks like `60 Hz`) with half the bandwidth! | Used in analog TV (`NTSC`/`PAL`); causes visible combing/flicker on thin horizontal lines.                                                              |
| **Interactive vs. Non-Interactive CG** | **Non-Interactive (Passive):** User has zero live control over image changes (e.g., TV broadcasts, movie titles, screensavers). **Interactive:** Two-way live loop via mouse/keyboard/VR controller updating the screen in milliseconds (e.g., CAD, video games, flight simulators).                    | Every modern GUI/game engine is Interactive CG.                                                                                                         |

> [!example] Solved Numerical 1.1 — Frame Buffer Memory & Bandwidth Calculation
> **Problem:** A raster monitor has a resolution of **$1280 \times 1024$** pixels with **$24\text{-bit}$ True Color** and refreshes at **$60\text{ Hz}$**. Calculate: (a) Minimum Frame Buffer size in Megabytes (`MB`), (b) Total data transfer bandwidth required in `MB/s` to refresh the screen.
>
> **Solution:**
> 1. **Total Pixels:** $1280 \times 1024 = 1,310,720\text{ pixels}$.
> 2. **Bytes per Pixel:** $\frac{24\text{ bits}}{8} = 3\text{ Bytes/pixel}$.
> 3. **Frame Buffer Size:**
>    $$\text{Size} = 1,310,720 \times 3 = 3,932,160\text{ Bytes}$$
>    - In binary MiB ($\div 1024^2$): $\frac{3,932,160}{1,048,576} = \mathbf{3.75\text{ MiB}}$ *(or in decimal MB $\div 10^6 \approx \mathbf{3.93\text{ MB}}$)*. Always write both in university exams!
> 4. **Refresh Bandwidth (at $60\text{ frames/sec}$):**
>    $$\text{Bandwidth} = 3.75\text{ MiB} \times 60 = \mathbf{225\text{ MiB/sec}} \quad (\approx 1.8\text{ Gbps})$$

> [!info] **Color Look-Up Table (CLUT / Indexed Color) — Bonus Exam Concept**
> Why waste $24\text{ bits/pixel}$ if an image only uses $256$ colors? Store an **$8\text{-bit}$ index (`0..255`)** inside the Frame Buffer instead, and use a small fast **`256 × 24-bit` Look-Up Table (Palette)** inside the **RAMDAC**! Frame buffer memory shrinks by **$3\times$** while still outputting full 24-bit analog RGB precision for the chosen 256 shades!

---

## 1.2 Display Technologies: CRT, Raster vs. Random Scan & Color CRTs

### A. Cathode Ray Tube (CRT) — Components & Exact Physics Working

![CRT Internal Anatomy & Shadow Mask Color CRT](assets/crt_shadow_mask.png)

**Step-by-Step Working Principle (How Light Appears on Glass):**
1. **Thermionic Emission (Heating Filament & Cathode):** An electric current heats a wire filament, boiling free **electrons** off a cylindrical metal **Cathode** (`negative potential`).
2. **Brightness Control (Control Grid):** A negatively biased metal cylinder with a tiny pinhole surrounds the cathode. Making the Control Grid *more negative* repels electrons $\implies$ dimmer pixel; making it *less negative* lets more electrons escape $\implies$ brighter pixel!
3. **Beam Shaping (Focusing Anode):** Electrostatic plates (or magnetic coils) bend diverging electrons toward the screen axis so they converge into a needle-sharp **razor-thin spot** exactly at the phosphor plane (preventing blurry spots).
4. **Acceleration (Accelerating Anode):** A massive positive high-voltage anode (`15,000–25,000 V`) rockets electrons toward the glass faceplate at high kinetic energy.
5. **Beam Steering (Deflection Plates / Magnetic Coils):** Two perpendicular coil/plate pairs steer the negatively charged beam:
   - **Horizontal Deflection** moves the beam left $\leftrightarrow$ right ($x$-axis).
   - **Vertical Deflection** moves the beam top $\leftrightarrow$ bottom ($y$-axis).
6. **Photon Emission (Phosphor Coating):** High-speed electrons slam into phosphor crystals coated inside the faceplate, transferring kinetic energy to outer-shell electrons:
   - **Fluorescence:** Light emitted *while* the beam continuously strikes the phosphor.
   - **Phosphorescence:** Afterglow emitted *after* the beam leaves (governed by **Persistence**).

| Display Metric | Advantages of CRT | Disadvantages of CRT |
|---|---|---|
| **Visuals & Speed** | Infinite continuous color gamut, deep true blacks, **zero motion blur** (`sub-ms` phosphor decay), wide viewing angles ($170^\circ+$), supports **multiple native resolutions** cleanly without scaling blur. | Extremely **bulky, heavy & fragile** glass vacuum tube (needs long neck for beam deflection!). |
| **Power & Safety** | Cheap mature manufacturing historically, instant pixel response time. | **High power consumption & heat**, emits low-level **X-rays / electromagnetic interference**, geometry distortion near corners (`pincushion`/`barrel`), **visible flicker** at low refresh rates ($\le 60\text{ Hz}$). |

---

### B. Raster Scan vs. Random Scan (Vector) Displays

```mermaid
flowchart LR
    subgraph Raster["Raster Scan Architecture"]
        direction TB
        CPU1["Application / CPU"] --> FB["Frame Buffer<br>(Pixel Intensity Matrix)"]
        FB --> DC1["Video Controller"]
        DC1 --> CRT1["CRT (Zig-Zag Top-to-Bottom<br>Scanlines every frame)"]
    end
    subgraph Vector["Random Scan (Vector) Architecture"]
        direction TB
        CPU2["Application / CPU"] --> DL["Display File / Buffer<br>(Line-Drawing Commands)"]
        DL --> DC2["Display Processor"]
        DC2 --> CRT2["CRT (Steers Beam ONLY<br>along Picture Geometry)"]
    end
```

| Comparison Axis | Raster Scan Display (Modern Monitor / TV) | Random Scan / Vector Display (Calligraphic) |
|---|---|---|
| **Beam Movement** | Sweeps systematically top-to-bottom, left-to-right across **every scanline** regardless of whether pixels are black or lit. | Steers beam **directly only to parts of the screen** where lines must be drawn (`MoveTo(x1,y1)`, `LineTo(x2,y2)`). |
| **Memory Buffer Contents** | **Frame Buffer** stores discrete pixel color array (`bit map`). | **Display List / Refresh Display File** stores mathematical line/plotting instructions. |
| **Line Smoothness** | Suffers from **jaggies (staircase aliasing)** on diagonal lines; needs anti-aliasing. | **Razor-sharp smooth continuous lines** — zero jaggies! |
| **Shading & Realism** | **Excellent** for photorealistic textures, filled polygons, shadows, movies. | **Poor** for filled realistic scenes (cannot practically fill dense shaded surfaces). |
| **Resolution & Refresh** | Limited by grid resolution; constant refresh rate (`60 Hz`). | Very high effective resolution; refresh slows down / flickers if scene has **too many lines** (`> 50,000` vectors). |
| **Best Use Cases** | Desktops, gaming, movies, photography, GUI OS. | Early CAD plotters, air traffic radar scopes, oscilloscopes (`Asteroids` arcade!). |

---

### C. Color CRT Techniques: Beam Penetration vs. Shadow Mask

| Feature | Beam Penetration Method | Shadow Mask Method |
|---|---|---|
| **Used In** | **Random-Scan (Vector)** Color Monitors | **Raster-Scan** Color Monitors & TVs (vastly dominant!) |
| **Phosphor Screen** | Coated with **2 layers only**: **Red (outer)** and **Green (inner)**. | Coated with tiny RGB **phosphor dot triads** (`Delta` triangle or `Inline` stripes). |
| **Electron Guns** | **1 Electron Gun** | **3 Electron Guns** (one each for **Red**, **Green**, **Blue**). |
| **Mechanism** | Acceleration **voltage speed** picks color: **Slow beam** excites outer **Red** only; **Fast beam** punches through to inner **Green**; **Medium speeds** excite both $\implies$ **Orange** & **Yellow**. | A perforated metal **Shadow Mask** sits right behind the screen so each gun's beam passes through an aperture at a fixed angle and hits **only its matching R, G, or B dot**! |
| **Color Range** | **Only 4 colors** (Red, Green, Orange, Yellow). | **Millions of colors** (`True Color` additive `R+G+B` mixing). |
| **Speed / Cost / Flaw** | **Cheaper** (no mask alignment!), crisp vector lines — **slow** voltage switching, very limited colors. | **Slightly dimmer** (shadow mask blocks ~70–80% of electrons as heat!) and complex gun convergence, but full color realism. |

> [!info] **Quick Exam Extra — Flat Panel Displays (`Emissive` vs `Non-Emissive`)**
> - **Emissive Displays** convert electrical energy **directly into light**: **Plasma Panels** (ionize Neon/Xenon gas into UV hitting RGB phosphor), **LED / OLED** (electroluminescent organic/semiconductor diodes — true blacks because individual pixels turn off!).
> - **Non-Emissive Displays** use optical effects (polarization/refraction) on an external light source (**Backlight**): **LCD (Liquid Crystal Display)** twists nematic crystal molecules under voltage between crossed polarizers to block or pass white backlight.

---

## 1.3 GKS (Graphical Kernel System)

### Why Was GKS Invented? (Shortcoming Before 1977)
In the 1970s, writing a graphics app meant hardcoding hardware-specific commands for a single Tektronix CRT or CalComp plotter. Moving the software to a different display meant **rewriting the entire graphics engine**. **GKS (ISO 7942 — 1977/1985)** became the **first international standard for 2D vector computer graphics**, introducing **device independence** (`write once, draw on any plotter, CRT, or printer via standardized Workstation drivers`).

```mermaid
flowchart LR
    APP["Application Program<br>(World Coordinates WC)"] --> GKS["GKS Kernel<br>(Normalization WC -> NDC [0,1]x[0,1])"]
    GKS --> WS1["Workstation Driver 1<br>(CRT Monitor DC)"]
    GKS --> WS2["Workstation Driver 2<br>(Pen Plotter DC)"]
    GKS --> WS3["Workstation Driver 3<br>(Metafile GKSM Storage)"]
```

### Key Architectural Concepts of GKS (Exam Gold)
1. **3 Standardized Coordinate Systems:**
   - **World Coordinates (`WC`):** Application user units (e.g., meters, miles, years — unbounded Cartesian floating-point space).
   - **Normalized Device Coordinates (`NDC`):** Device-independent unit square **$[0, 1] \times [0, 1]$**. Normalization transformation maps different scenes into a shared virtual canvas!
   - **Device Coordinates (`DC`):** Exact integer pixel/step addresses of physical hardware (e.g., `1024×768` CRT or `4000×3000` plotter steps) via **Workstation Transformation**.
2. **The 6 Core GKS Output Primitives:**
   - **`POLYLINE`:** Sequence of connected straight line segments given vertex array $(x_1,y_1)\dots(x_n,y_n)$.
   - **`POLYMARKER`:** Draws identical symbol glyphs (`+`, `*`, `o`, `.`) at a list of points (ideal for scatter plots!).
   - **`TEXT`:** Draws character strings at position `(x, y)` with font/height/path attributes.
   - **`FILL AREA`:** Closed polygon boundary filled with solid color, hatch pattern, or tile.
   - **`CELL ARRAY`:** 2D rectangular grid of color indices (raster bitmap support inside vector GKS).
   - **`GDP` (Generalized Drawing Primitive):** Hook for hardware-accelerated standard curves (circles, splines, arcs).
3. **3 Logical Input Modes (How Interactive Input Works):**
   - **Request Mode:** Program halts (`blocks`) until user presses trigger (like `scanf` / synchronous click).
   - **Sample Mode:** Program immediately reads current state of mouse/slider **without waiting** (polling in a game loop!).
   - **Event Mode:** Input device pushes timestamped event packets into an **input queue** asynchronously whenever triggered (mouse clicks, keypresses).
4. **Workstation & Segments:** A *Workstation* abstracts `1 Display + N Input Devices` via a unique ID. **Segments** group primitives into named manipulable objects (`transform, highlight, visibility, delete`) stored for reuse! **Bundled Attributes** link appearance to a workstation table index (`color/line-style` per device capability) vs **Individual Attributes** (`set globally`). *(Extension to 3D led to `GKS-3D` and **`PHIGS`**).*

---

## 1.4 Hardcopy & Input Devices: Printers, Plotters & Scanners

### A. Printers: Impact vs. Non-Impact Mechanisms

| Category & Printer Type | Internal Mechanism (How Ink Hits Paper) | Speed / DPI / Cost | Key Pros, Cons & Exam Use Case |
|---|---|---|---|
| **Impact — Dot Matrix** | Printhead contains **9 or 24 tiny steel pins**. Solenoids fire pins through an inked cloth ribbon onto paper, forming characters out of dot grids. | Slow (`CPS`), Low DPI (`72–360`), Very cheap ribbon. | **ONLY printer capable of multi-part carbon copies** (bank receipts, railway bills, invoices); very noisy, poor photo quality. |
| **Impact — Daisy Wheel / Chain Line Printer** | Pre-molded raised typefaces on plastic/metal petal spokes (**Daisy Wheel**) or high-speed rotating chains strike ribbon against paper. | High speed for text (`300–2000 LPM`), crisp letter quality. | Zero graphics capability (`Daisy Wheel`), noisy; legacy mainframe bulk billing statements. |
| **Non-Impact — Inkjet (Thermal / Piezoelectric)** | **Thermal (Bubble-Jet):** Micro-resistor boils ink to create a vapor bubble forcing a droplet out. **Piezo (Epson):** Piezoelectric crystal flexes mechanically to pump exact ink drops. | Medium speed (`10–25 PPM`), High DPI (`1200–4800`), Low hardware cost, **high ink-per-page cost**. | Best cheap photo/color printer; ink nozzles clog if unused, ink smudges when wet. |
| **Non-Impact — Laser Printer (6-Step Xerography)** | Laser sweeps negatively charged **Photosensitive Drum** neutralizing pixels where toner should stick $\to$ attracts **positively charged dry toner powder** $\to$ transfers to paper $\to$ **Heated Fuser Rollers** melt plastic toner permanently into fibers! | Fast (`20–100+ PPM`), Crisp `600–2400 DPI`, **Lowest cost per page** for bulk text. | Quiet, razor-sharp office documents, high uptime; higher upfront cost & warm-up time (`fuser heat`). |
| **Non-Impact — Thermal Printer** | **Direct Thermal:** Heated printhead darkens chemically treated heat-sensitive paper directly (zero ink!). **Thermal Transfer:** Melts wax/resin ribbon onto labels. | Silent, zero ink cartridges needed. | **POS billing receipts, shipping barcodes, ATMs**; direct thermal prints fade under heat/sunlight over months. |

> [!tip] **6 Golden Steps of a Laser Printer (Mnemonic: C-E-D-T-F-C)**
> **1. Charge** (Corona wire places uniform `-` charge on drum) $\to$ **2. Expose** (Laser selectively discharges image dots) $\to$ **3. Develop** (Charged toner clings to exposed areas) $\to$ **4. Transfer** (Paper receives strong charge pulling toner off drum) $\to$ **5. Fuse** (Hot pressure rollers melt toner into paper) $\to$ **6. Clean** (Blade wipes residual toner for next page).

---

### B. Plotters (Vector Hardcopy) & Printers vs. Plotters

Unlike printers (which rasterize lines into tiny ink dots row by row), **Plotters** move physical pens across paper following **continuous vector coordinates `(Move(x,y), Draw(x,y))`** — yielding razor-sharp diagonal CAD blueprints without jaggies!

- **Drum Plotter:** Paper rolls forward/backward over a rotating cylindrical drum ($X$-axis) while a carriage slides the pen left/right along a bar above ($Y$-axis). *Compact footprint, supports extremely long continuous architectural rolls!*
- **Flatbed Plotter:** Paper is clamped **flat and stationary** on a horizontal table; a 2-axis gantry arm moves the pen in both $X$ and $Y$. *Higher mechanical precision, handles thick poster board/aluminum sheets/PCB film that can't bend around a drum!*
- **Inkjet / Electrostatic Large-Format Plotter:** Replaces slow mechanical pens with wide-format inkjet/electrostatic heads for modern 36–60 inch color GIS maps and construction CAD.

| Feature | Printer | Plotter |
|---|---|---|
| **Data Interpretation** | Converts output into **raster pixel bitmaps** (horizontal dot scanlines). | Interprets **continuous vector commands** (coordinates, arcs, HP-GL). |
| **Typical Media Size** | Small office sizes (`A4`, `A3`, `Letter`). | Massive engineering rolls (`A1`, `A0`, `36"+` wide). |
| **Line & Curve Quality** | Raster dots; subtle stair-stepping if low DPI. | Continuous crisp physical lines, exact tolerances. |
| **Speed & Cost** | Fast for dense filled photos & office docs; cheap. | Slower with mechanical pens (fast for sparse wireframe schematics); specialized & costly. |

---

### C. Image Scanners & Basic Input Devices

- **Working of a Scanner:** Bright cold-cathode/LED lamp illuminates the page $\to$ mirrors and lens focus reflected light onto a photosensor strip:
  - **CCD (Charge-Coupled Device):** High dynamic range, deep depth-of-field (can capture slightly lifted book spines sharply), uses mirrors/lens.
  - **CIS (Contact Image Sensor):** LED + tight sensor bar sits millimeters from glass; ultra-thin, USB-powered, cheaper, shallow focus.
- **4 Types of Scanners:**
  1. **Flatbed Scanner:** Stationary glass bed; sensor carriage glides underneath. Best for books, fragile photos, bound notes (`1200–4800 Optical DPI`).
  2. **Sheet-Fed (ADF) Scanner:** Stationary sensor; motor rollers feed loose sheets past it rapidly (`duplex high-speed office digitization`, cannot scan bound books!).
  3. **Handheld Scanner:** User manually drags compact wand across surface; cheap/portable, suffers hand-jitter distortion.
  4. **Drum Scanner:** Document wrapped on fast spinning glass cylinder read by **Photomultiplier Tubes (`PMT`)** instead of CCD; **highest quality (`10,000+ DPI`)** for museum/magazine pre-press!
- **Optical vs. Interpolated Resolution:** **Optical (`True`) DPI** is real physical sensor cells per inch (e.g., `1200×2400`). **Interpolated DPI** software-guesses extra pixels between readings (no real new detail!).
- **Other Core CG Inputs (Quick Recall):** *Mouse* (relative 2D delta via optical CMOS sensor vs legacy mechanical ball), *Trackball*, *Light Pen* (photocell detects CRT beam arrival time at exact `(x,y)`!), *Graphics Tablet / Digitizer* (electromagnetic grid with pressure sensitivity for artists), *Joystick*.

---

## 1.5 DDA (Digital Differential Analyzer) Line Drawing Algorithm

### Core Theory & Derivation
Given endpoints $(x_1, y_1)$ and $(x_2, y_2)$, the continuous line equation is $y = mx + b$ where slope **$m = \frac{\Delta y}{\Delta x} = \frac{y_2 - y_1}{x_2 - x_1}$**.
- Instead of multiplying $m \cdot x$ at every step, DDA uses the **differential increment** between adjacent steps:
  - **Case 1 (Gentle Slope, $|m| \le 1$, i.e., $|\Delta x| \ge |\Delta y|$):** Sample at unit **$X$** intervals ($\Delta x_{step} = \pm 1$) and increment $y$ by **$m$** (so no pixel gaps occur!):
    $$x_{k+1} = x_k \pm 1, \qquad y_{k+1} = y_k \pm m$$
  - **Case 2 (Steep Slope, $|m| > 1$, i.e., $|\Delta y| > |\Delta x|$):** Stepping by $x+1$ would jump vertically by $>1$ pixel leaving **holes in the line!** So instead sample at unit **$Y$** intervals ($\Delta y_{step} = \pm 1$) and increment $x$ by **$\frac{1}{m}$**:
    $$y_{k+1} = y_k \pm 1, \qquad x_{k+1} = x_k \pm \frac{1}{m}$$

**Unified Pseudocode (Handles ALL Directions & Slopes!):**
```text
function DDA_Line(x1, y1, x2, y2):
    dx = x2 - x1
    dy = y2 - y1
    steps = max(|dx|, |dy|)
    x_inc = dx / steps          // floating-point!
    y_inc = dy / steps          // floating-point!
    x = x1;  y = y1
    plot(round(x), round(y))
    for k = 1 to steps:
        x = x + x_inc
        y = y + y_inc
        plot(round(x), round(y))
```

> [!example] Solved DDA Numericals (All 3 Exam Cases: `|m|<1`, `|m|>1`, Negative Slope)
> **Case A (`0 < m < 1`): Rasterize line from $(2, 3)$ to $(9, 6)$**
> - $dx = 9 - 2 = 7$, $dy = 6 - 3 = 3 \implies \text{steps} = \max(7, 3) = 7$.
> - $x_{inc} = 7/7 = 1$, $y_{inc} = 3/7 \approx 0.4286$.
> - Step Trace `(k, x, y, Plotted Pixel)`:
>   - Init: `(2, 3)` $\to$ **`(2, 3)`**
>   - `k=1`: `(3, 3.43)` $\to$ **`(3, 3)`**
>   - `k=2`: `(4, 3.86)` $\to$ **`(4, 4)`**
>   - `k=3`: `(5, 4.29)` $\to$ **`(5, 4)`**
>   - `k=4`: `(6, 4.71)` $\to$ **`(6, 5)`**
>   - `k=5`: `(7, 5.14)` $\to$ **`(7, 5)`**
>   - `k=6`: `(8, 5.57)` $\to$ **`(8, 6)`**
>   - `k=7`: `(9, 6.00)` $\to$ **`(9, 6)`**
>
> **Case B (Steep `|m| > 1`): Rasterize line from $(1, 1)$ to $(4, 7)$**
> - $dx = 3$, $dy = 6 \implies \text{steps} = 6$.
> - $x_{inc} = 3/6 = 0.5$, $y_{inc} = 6/6 = 1$.
> - Points: `(1, 1)` $\to$ `(1.5, 2)→(2, 2)` $\to$ `(2.0, 3)→(2, 3)` $\to$ `(2.5, 4)→(3, 4)` $\to$ `(3.0, 5)→(3, 5)` $\to$ `(3.5, 6)→(4, 6)` $\to$ `(4.0, 7)→(4, 7)`. *(Zero vertical gaps!)*
>
> **Case C (Negative Slope / Right-to-Left): Rasterize line from $(8, 5)$ to $(4, 3)$**
> - $dx = 4 - 8 = -4$, $dy = 3 - 5 = -2 \implies \text{steps} = \max(|-4|, |-2|) = 4$.
> - $x_{inc} = -4/4 = -1$, $y_{inc} = -2/4 = -0.5$.
> - Points: `(8,5)` $\to$ `(7, 4.5)→(7,5)` $\to$ `(6, 4.0)→(6,4)` $\to$ `(5, 3.5)→(5,4)` $\to$ `(4, 3.0)→(4,3)`.

> [!warning] **Shortcomings of DDA (Why Bresenham Replaced It)**
> 1. **Floating-Point Arithmetic:** Repeated additions on `float` (`0.428571...`) are **much slower** in hardware/embedded display controllers than integer arithmetic.
> 2. **Cumulative Rounding Drift:** Truncation errors accumulate over very long lines, causing pixel coordinates to **drift away from the true ideal path**!
> 3. **`round()` Overhead:** Every single pixel requires an expensive floating-point rounding operation.

---

## 1.6 Bresenham’s Line Drawing Algorithm

![Bresenham Line Grid Plot (20,10) to (30,18)](assets/dda_vs_bresenham_line.png)

### Exact First-Principles Integer Derivation (Memorize Every Step for 10-Mark Derivations!)
Assume slope $0 < m < 1$ ($\Delta x > \Delta y > 0$) moving left-to-right. Suppose we just plotted **$(x_k, y_k)$**. At the next column **$x_{k+1} = x_k + 1$**, only TWO candidate pixels exist vertically:
- **Lower pixel (`East`):** $(x_k + 1, y_k)$
- **Upper pixel (`North-East`):** $(x_k + 1, y_k + 1)$

The **exact continuous $y$** at column $x_k + 1$ is:
$$y = m(x_k + 1) + b$$

Define vertical distances from the continuous line to the **lower pixel ($d_1$)** and **upper pixel ($d_2$)**:
$$d_1 = y - y_k = m(x_k + 1) + b - y_k$$
$$d_2 = (y_k + 1) - y = y_k + 1 - m(x_k + 1) - b$$

Subtract them to test which candidate is closer (`d1 < d2` means line is closer to lower pixel `y_k`):
$$d_1 - d_2 = 2m(x_k + 1) - 2y_k + 2b - 1$$

Substitute $m = \frac{\Delta y}{\Delta x}$ and **multiply both sides by $\Delta x$** (since $\Delta x > 0$, multiplying preserves sign!) to **destroy all fractions forever**:
$$p_k = \Delta x (d_1 - d_2) = 2\Delta y \cdot x_k - 2\Delta x \cdot y_k + \underbrace{2\Delta y + \Delta x(2b - 1)}_{\text{Constant } c}$$

**1. Update Rule ($p_{k+1} - p_k$):** Subtract step $k$ from step $k+1$ (the constant $c$ cancels completely!):
$$p_{k+1} - p_k = 2\Delta y(x_{k+1} - x_k) - 2\Delta x(y_{k+1} - y_k)$$
Since $x_{k+1} - x_k = 1$:
- **If $p_k < 0$** ($d_1 < d_2$, line closer to lower pixel): Plot **$(x_k + 1, y_k)$**, so $y_{k+1} - y_k = 0$:
  $$p_{k+1} = p_k + 2\Delta y$$
- **If $p_k \ge 0$** ($d_1 \ge d_2$, line closer to upper pixel): Plot **$(x_k + 1, y_k + 1)$**, so $y_{k+1} - y_k = 1$:
  $$p_{k+1} = p_k + 2\Delta y - 2\Delta x$$

**2. Initial Parameter ($p_0$ at $(x_0, y_0)$):** Since $(x_0, y_0)$ lies on the line, $y_0 = m x_0 + b \implies b = y_0 - \frac{\Delta y}{\Delta x}x_0$. Plugging into $p_0$:
$$p_0 = 2\Delta y x_0 - 2\Delta x y_0 + 2\Delta y + 2\Delta x\left(y_0 - \frac{\Delta y}{\Delta x}x_0\right) - \Delta x = \mathbf{2\Delta y - \Delta x}$$

> [!info] **What About Steep Lines (`|m| > 1`) & All Directions?**
> - If **`|dy| > |dx|`**: Simply **swap the roles of $x$ and $y$!** Step $y$ by $\pm 1$ each iteration, set $p_0 = 2|\Delta x| - |\Delta y|$, update $+2|\Delta x|$ if $p_k < 0$ else $+2|\Delta x| - 2|\Delta y|$ while stepping $x$!
> - Use `sx = +1` (or `-1` if `x2 < x1`) and `sy = +1` (or `-1` if `y2 < y1`) so **one generalized integer loop draws all 8 octants!**

> [!example] Solved Bresenham Line Numericals (`0 < m < 1` and `|m| > 1`)
> **Problem A (Classic Exam Benchmark): Draw line from $(20, 10)$ to $(30, 18)$**
> - $\Delta x = 30 - 20 = 10$, $\Delta y = 18 - 10 = 8$ ($\Delta x > \Delta y \implies$ step along $x$).
> - Precompute integer constants: **$2\Delta y = 16$**, **$2\Delta y - 2\Delta x = 16 - 20 = -4$**.
> - Initial decision parameter: **$p_0 = 2\Delta y - \Delta x = 16 - 10 = 6$**.
> - Plot start point **`(20, 10)`**, then iterate $k = 0 \dots 9$:
>
> | Step `k` | Current $p_k$ | Decision ($p_k < 0$?) | Plotted Pixel $(x_{k+1}, y_{k+1})$ | Next $p_{k+1}$ Calculation |
> |---|---|---|---|---|
> | **0** | **`6`** | $\ge 0$ (NE) | **`(21, 11)`** | $6 + (-4) = 2$ |
> | **1** | **`2`** | $\ge 0$ (NE) | **`(22, 12)`** | $2 + (-4) = -2$ |
> | **2** | **`-2`** | $< 0$ (E) | **`(23, 12)`** | $-2 + 16 = 14$ |
> | **3** | **`14`** | $\ge 0$ (NE) | **`(24, 13)`** | $14 + (-4) = 10$ |
> | **4** | **`10`** | $\ge 0$ (NE) | **`(25, 14)`** | $10 + (-4) = 6$ |
> | **5** | **`6`** | $\ge 0$ (NE) | **`(26, 15)`** | $6 + (-4) = 2$ |
> | **6** | **`2`** | $\ge 0$ (NE) | **`(27, 16)`** | $2 + (-4) = -2$ |
> | **7** | **`-2`** | $< 0$ (E) | **`(28, 16)`** | $-2 + 16 = 14$ |
> | **8** | **`14`** | $\ge 0$ (NE) | **`(29, 17)`** | $14 + (-4) = 10$ |
> | **9** | **`10`** | $\ge 0$ (NE) | **`(30, 18)`** | Done! |
>
> **Problem B (Steep Slope `|m| > 1`): Draw line from $(5, 2)$ to $(8, 9)$**
> - $|\Delta x| = 3$, $|\Delta y| = 7 \implies$ $|\Delta y| > |\Delta x|$, so **step along $y$** (`y` goes $2 \to 9$)!
> - Constants: $2|\Delta x| = 6$, $2|\Delta x| - 2|\Delta y| = 6 - 14 = -8$, initial $p_0 = 2|\Delta x| - |\Delta y| = 6 - 7 = \mathbf{-1}$.
> - Trace from **`(5, 2)`**:
>   - `k=0 (p=-1 < 0)`: plot `(5, 3)`, `p1 = -1 + 6 = 5`
>   - `k=1 (p=5 >= 0)`: plot `(6, 4)`, `p2 = 5 - 8 = -3`
>   - `k=2 (p=-3 < 0)`: plot `(6, 5)`, `p3 = -3 + 6 = 3`
>   - `k=3 (p=3 >= 0)`: plot `(7, 6)`, `p4 = 3 - 8 = -5`
>   - `k=4 (p=-5 < 0)`: plot `(7, 7)`, `p5 = -5 + 6 = 1`
>   - `k=5 (p=1 >= 0)`: plot `(8, 8)`, `p6 = 1 - 8 = -7`
>   - `k=6 (p=-7 < 0)`: plot `(8, 9)`!

### DDA vs. Bresenham Line Algorithm (Exam Comparison Table)

| Feature | DDA Line Algorithm | Bresenham’s Line Algorithm |
|---|---|---|
| **Arithmetic Type** | **Floating-point** addition & division (`float`) | **100% Integer** addition, subtraction & bit-shift (`×2`) |
| **Rounding** | Calls `round()` at every pixel | **Zero rounding needed!** |
| **Speed & Hardware** | Slower; costly for vintage/embedded GPUs | **Blazing fast**; easily etched straight into silicon hardware |
| **Accuracy Over Long Lines** | Suffers cumulative floating-point drift | **Exact optimal integer pixels**; zero drift |
| **Ease of Coding** | Slightly shorter (4 lines) | Needs octant swap/signs for full generalization |

---

## 1.7 Bresenham’s & Midpoint Circle Drawing Algorithm

![Midpoint / Bresenham Circle 8-Way Symmetry (r = 8)](assets/bresenham_circle_octants.png)

### 8-Way Symmetry (Compute $45^\circ$, Get $360^\circ$ Free!)
A circle centered at $(0,0)$ is symmetric across the $X$-axis, $Y$-axis, line $y=x$, and line $y=-x$. Therefore, computing just **1 octant** (`1/8th` of the circle) from **$(0, r)$** clockwise down until **$x = y$** immediately gives **8 pixels per iteration** (shifted by center $(x_c, y_c)$):
$$(x_c \pm x,\; y_c \pm y) \quad \text{and} \quad (x_c \pm y,\; y_c \pm x)$$

### BOTH Derivations Explained (Never Lose Marks Over $1 - r$ vs $3 - 2r$!)
Universities test two slightly different integer circle derivations — know **which formula belongs to which name**:

#### 1. Midpoint Circle Algorithm (Foley/Hearn & Baker Standard — **`p0 = 1 - r`**)
Define the implicit circle function:
$$f_{circle}(x, y) = x^2 + y^2 - r^2 \quad \begin{cases} < 0 & \text{if inside circle} \\ = 0 & \text{if on boundary} \\ > 0 & \text{if outside circle} \end{cases}$$
After plotting $(x_k, y_k)$ in Octant 1 (`0` to `45°` from top `(0,r)` moving right), the next candidate pixels are **`E` $(x_k+1, y_k)$** and **`SE` $(x_k+1, y_k-1)$**. Evaluate $f_{circle}$ at their **midpoint** $M = (x_k + 1,\; y_k - \frac{1}{2})$:
$$p_k = f_{circle}\!\left(x_k + 1,\; y_k - \frac{1}{2}\right) = (x_k + 1)^2 + \left(y_k - \frac{1}{2}\right)^2 - r^2$$
- **If $p_k < 0$:** Midpoint $M$ is *inside* the circle $\implies$ upper pixel **$(x_k+1, y_k)$** is closer!
  $$p_{k+1} = p_k + 2(x_k + 1) + 1 = p_k + 2x_{k+1} + 1$$
- **If $p_k \ge 0$:** Midpoint $M$ is *on or outside* $\implies$ lower diagonal pixel **$(x_k+1, y_k-1)$** is closer!
  $$p_{k+1} = p_k + 2(x_k + 1) + 1 - 2(y_k - 1) = p_k + 2x_{k+1} + 1 - 2y_{k+1}$$
- **Initial Value at $(0, r)$:** $p_0 = 1^2 + (r - \frac{1}{2})^2 - r^2 = \frac{5}{4} - r$. Rounding $\frac{5}{4} \approx 1$ gives pure integer **$p_0 = 1 - r$** *(exact same integer decisions whenever $r$ is integer!)*.

#### 2. Bresenham’s Original Circle Algorithm (**`d0 = 3 - 2r`**)
Instead of testing the midpoint, Bresenham compares the **sum of squared distances** to the true radius between `E` ($D(E) = (x_k+1)^2 + y_k^2 - r^2$, always $> 0$) and `SE` ($D(SE) = (x_k+1)^2 + (y_k-1)^2 - r^2$, always $\le 0$), defining $d_k = D(E) + D(SE) = 2(x_k+1)^2 + y_k^2 + (y_k-1)^2 - 2r^2$:
- At $(0, r)$: **$d_0 = 2(1) + r^2 + (r-1)^2 - 2r^2 = 3 - 2r$**.
- If **$d_k < 0$**: Pick $(x_k+1, y_k)$ (`y` stays!) and update **$d_{k+1} = d_k + 4x_k + 6$**.
- If **$d_k \ge 0$**: Pick $(x_k+1, y_k-1)$ (`y` drops!) and update **$d_{k+1} = d_k + 4(x_k - y_k) + 10$**.

> [!example] Solved Circle Numericals (`r = 8` via Midpoint AND `r = 10` via Bresenham `3 - 2r`)
> **Problem A (Midpoint Circle, Center `(0, 0)`, Radius `r = 8`):**
> - Start $(x_0, y_0) = (0, 8)$, **$p_0 = 1 - r = 1 - 8 = -7$**. Repeat while $x \le y$:
>
> | `k` | Current $(x_k, y_k)$ | $p_k$ | Action | Next $(x_{k+1}, y_{k+1})$ | Next $p_{k+1}$ Calculation |
> |---|---|---|---|---|---|
> | **0** | `(0, 8)` | **`-7`** ($<0$) | `x++, y` stays | **`(1, 8)`** | $-7 + 2(1) + 1 = -4$ |
> | **1** | `(1, 8)` | **`-4`** ($<0$) | `x++, y` stays | **`(2, 8)`** | $-4 + 2(2) + 1 = 1$ |
> | **2** | `(2, 8)` | **`1`** ($\ge 0$) | `x++, y--` | **`(3, 7)`** | $1 + 2(3) + 1 - 2(7) = -6$ |
> | **3** | `(3, 7)` | **`-6`** ($<0$) | `x++, y` stays | **`(4, 7)`** | $-6 + 2(4) + 1 = 3$ |
> | **4** | `(4, 7)` | **`3`** ($\ge 0$) | `x++, y--` | **`(5, 6)`** | $3 + 2(5) + 1 - 2(6) = 2$ |
> | **5** | `(5, 6)` | **`2`** ($\ge 0$) | `x=6 > y=5` $\to$ **STOP!** | — | First octant ends cleanly! |
>
> - **Final Octant 1 Points:** `(0,8), (1,8), (2,8), (3,7), (4,7), (5,6)`.
> - *Exam Tip:* If centered at **`(xc, yc) = (10, 20)`**, simply add `(10, 20)` to all 8 reflections! E.g., point `(3, 7)` yields `(13, 27), (7, 27), (13, 13), (7, 13), (17, 23), (3, 23), (17, 17), (3, 17)`.
>
> **Problem B (Bresenham `d0 = 3 - 2r`, Center `(0, 0)`, Radius `r = 10`):**
> - Start $(0, 10)$, **$d_0 = 3 - 2(10) = -17$** (use *old* `x_k, y_k` inside $+4x_k+6$ and $+4(x_k-y_k)+10$!):
>   - `(0,10)`, $d=-17<0 \implies$ next `(1,10)`, $d_1 = -17 + 4(0) + 6 = -11$
>   - `(1,10)`, $d=-11<0 \implies$ next `(2,10)`, $d_2 = -11 + 4(1) + 6 = -1$
>   - `(2,10)`, $d=-1<0 \implies$ next `(3,10)`, $d_3 = -1 + 4(2) + 6 = 13$
>   - `(3,10)`, $d=13\ge 0 \implies$ next `(4,9)`, $d_4 = 13 + 4(3-10) + 10 = -5$
>   - `(4,9)`, $d=-5<0 \implies$ next `(5,9)`, $d_5 = -5 + 4(4) + 6 = 17$
>   - `(5,9)`, $d=17\ge 0 \implies$ next `(6,8)`, $d_6 = 17 + 4(5-9) + 10 = 11$
>   - `(6,8)`, $d=11\ge 0 \implies$ next `(7,7)`, **$x = y \implies$ STOP!**
> - **Octant 1 Pixels for $r=10$:** `(0,10), (1,10), (2,10), (3,10), (4,9), (5,9), (6,8), (7,7)`. *(Check: $7^2+7^2=98 \approx 100$!)*

---

## 1.8 Other Core Scan-Conversion Basics: Midpoint Ellipse & Polygon Filling

Universities often ask short 4–5 mark questions on these two closely related Unit I scan-conversion topics:

### A. Midpoint Ellipse Algorithm (4-Way Symmetry!)
- An ellipse $\frac{x^2}{r_x^2} + \frac{y^2}{r_y^2} = 1$ only has **4-way symmetry** (`(±x, ±y)` — you CANNOT swap `(x,y)` unless $r_x = r_y$!).
- Quadrant 1 from `(0, r_y)` to `(r_x, 0)` splits into **two regions** where the tangent slope reaches **$-1$**:
  - **Region 1 (Top flat arc, slope $|\frac{dy}{dx}| < 1$):** Step **$x$ by $+1$** while **$2r_y^2 x < 2r_x^2 y$**, with initial $p1_0 = r_y^2 - r_x^2 r_y + \frac{1}{4}r_x^2$.
  - **Region 2 (Side steep arc, slope $|\frac{dy}{dx}| \ge 1$):** Switch to stepping **$y$ by $-1$** down to $y = 0$, starting from $(x_0, y_0)$ where Region 1 stopped!

### B. Polygon Filling Basics (Scanline vs. Seed Fill)
1. **Scanline Polygon Fill (Parity / Odd-Even Rule):** Intersect each horizontal scanline $y$ with polygon edges, sort intersection $x$-values ascending, and fill pixel pairs $(x_1 \to x_2),\; (x_3 \to x_4)\dots$. *(Shorten upper vertex by 1 scanline when two edges meet cleanly at a local extremum vs non-extremum so parity stays accurate!)*
2. **Boundary Fill (Seed Fill inside fixed boundary color):** Recursively expands outward from interior `(x,y)` until hitting `boundary_color` (`requires uniform border color`).
3. **Flood Fill (Bucket tool):** Replaces a connected interior `old_color` region (even with multi-colored borders!) with `new_color`.
4. **4-Connected vs. 8-Connected Neighborhood:**
   - **4-Connected (`N, S, E, W`):** Safer! Cannot accidentally leak diagonally across a 1-pixel thin diagonal wall, though it may miss diagonal alcoves.
   - **8-Connected (`+ NE, NW, SE, SW`):** Fills diagonal pockets, **dangerously leaks out** through thin 1-pixel staircase boundaries!

---

# Unit II - 2D Transformations, Viewing Pipeline & Clipping

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 2.1 Homogeneous Coordinates & Why $3 \times 3$ Matrices Rule CG

In standard 2D Cartesian coordinates $(x, y)$:
- **Scaling** and **Rotation** are **multiplicative**: $P' = M \cdot P$.
- **Translation** is **additive**: $P' = P + T$.

**The Problem:** You CANNOT multiply a $2\times 2$ matrix with a $2\times 1$ point to represent Translation! Without a uniform matrix representation, you cannot chain `Translate → Rotate → Scale → Translate` into **one precomputed GPU matrix** before transforming 1,000,000 vertices!

**The Solution — Homogeneous Coordinates:** Add a dummy 3rd coordinate $W$ (`usually W = 1`):
$$(x, y) \iff (x_h, y_h, W) \quad \text{where } x = \frac{x_h}{W},\; y = \frac{y_h}{W}$$
For standard points, **$W = 1 \implies P = \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$**, elevating every 2D geometric transform into a single **$3 \times 3$ matrix multiplication**!

---

## 2.2 Basic 2D Transformations: Translation, Rotation, Scaling, Reflection & Shear

*(Convention used across Foley/Hearn & Baker & OpenGL exams: **Column Vector Convention $P' = T \cdot P$** — transform matrices stand on the LEFT and multiply RIGHT-TO-LEFT!)*

### 1. Translation (`T(tx, ty)`)
Moves every point rigidly by fixed offsets $(t_x, t_y)$: $x' = x + t_x,\; y' = y + t_y$.
$$T(t_x, t_y) = \begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix}, \qquad T^{-1}(t_x, t_y) = \begin{bmatrix} 1 & 0 & -t_x \\ 0 & 1 & -t_y \\ 0 & 0 & 1 \end{bmatrix}$$

### 2. Rotation About Origin (`R(θ)` — Derivation Included!)
Let original point $(x, y)$ sit at polar radius $r$ and angle $\phi$, so **$x = r\cos\phi$**, **$y = r\sin\phi$**. Rotating **Counter-Clockwise (CCW)** by angle $+\theta$ moves it to angle $\phi + \theta$:
$$x' = r\cos(\phi + \theta) = r(\cos\phi\cos\theta - \sin\phi\sin\theta) = \mathbf{x\cos\theta - y\sin\theta}$$
$$y' = r\sin(\phi + \theta) = r(\sin\phi\cos\theta + \cos\phi\sin\theta) = \mathbf{x\sin\theta + y\cos\theta}$$

- **Counter-Clockwise (`+θ`):** $\quad R(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$
- **Clockwise (`-θ` / Inverse $R^{-1} = R^T$):** Since $\cos(-\theta)=\cos\theta$ and $\sin(-\theta)=-\sin\theta$:
  $$R(-\theta) = \begin{bmatrix} \cos\theta & \sin\theta & 0 \\ -\sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

### 3. Scaling About Origin (`S(sx, sy)`)
Changes object size ($s_x = s_y$: **Uniform Scaling** preserving proportions; $s_x \ne s_y$: **Differential Scaling** distorting shape; $0 < s < 1$: Shrink; $s > 1$: Enlarge).
$$S(s_x, s_y) = \begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad S^{-1} = \begin{bmatrix} 1/s_x & 0 & 0 \\ 0 & 1/s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

### 4. Reflection (Mirror Image — $180^\circ$ Flip in 3D Out of Plane)

| Mirror Axis / Line | Coordinate Mapping | $3 \times 3$ Homogeneous Reflection Matrix |
|---|---|---|
| **X-Axis (`y = 0`)** | $(x, y) \to (x, -y)$ | $\begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ |
| **Y-Axis (`x = 0`)** | $(x, y) \to (-x, y)$ | $\begin{bmatrix} -1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ |
| **Origin (`0,0` / $180^\circ$ Rot)** | $(x, y) \to (-x, -y)$ | $\begin{bmatrix} -1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ |
| **Line `y = x`** | $(x, y) \to (y, x)$ | $\begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ |
| **Line `y = -x`** | $(x, y) \to (-y, -x)$ | $\begin{bmatrix} 0 & -1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ |

- **Reflection About Arbitrary Line $y = mx + c$ (5-Step Composite Pipeline):**
  1. Translate y-intercept to origin: **$T(0, -c)$**
  2. Rotate line clockwise onto X-axis by $-\theta$ where $\tan\theta = m$: **$R(-\theta)$**
  3. Reflect across X-axis: **$M_x$**
  4. Rotate back by $+\theta$: **$R(\theta)$**
  5. Translate back up by $+c$: **$T(0, c)$**
  $$\mathbf{M_{line}} = T(0, c) \cdot R(\theta) \cdot M_x \cdot R(-\theta) \cdot T(0, -c)$$

### 5. Shearing (Slants Shape Like Italic Text — Preserves Area!)
- **X-Direction Shear ($sh_x$):** $x' = x + sh_x \cdot y$, $y' = y$ $\implies SH_x = \begin{bmatrix} 1 & sh_x & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$
- **Y-Direction Shear ($sh_y$):** $x' = x$, $y' = y + sh_y \cdot x$ $\implies SH_y = \begin{bmatrix} 1 & 0 & 0 \\ sh_y & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$

---

## 2.3 Composite Transformations & Fixed-Point Transforms

![2D Composite Pivot Rotation & Reflection Across y = x](assets/transformations_2d_composite.png)

> [!warning] **#1 Exam Trap — Matrix Order Matters (`Non-Commutative`!)**
> In general, **$T \cdot R \ne R \cdot T$** and **$S \cdot R \ne R \cdot S$**!
> Using **column vectors (`P' = M · P`)**, the **FIRST transform applied to the object sits on the FAR RIGHT**, and subsequent transforms stack to the **LEFT**:
> $$\text{Apply } M_1 \text{ first, then } M_2, \text{ then } M_3 \implies \mathbf{M_{net} = M_3 \cdot M_2 \cdot M_1}$$

### Rotation & Scaling About an Arbitrary Fixed Pivot Point $(x_f, y_f)$
Basic $R(\theta)$ and $S(s_x, s_y)$ always lock the **origin `(0,0)`** stationary. To keep an arbitrary point $(x_f, y_f)$ pinned in place:
1. **Translate pivot $(x_f, y_f)$ to origin:** $T(-x_f, -y_f)$ *(far right — happens FIRST!)*
2. **Apply Origin Rotation $R(\theta)$ or Scaling $S(s_x, s_y)$**
3. **Translate origin back to $(x_f, y_f)$:** $T(x_f, y_f)$ *(far left — happens LAST!)*

**Composite Arbitrary Pivot Rotation Matrix:**
$$M_{rot\_pivot} = T(x_f, y_f) \cdot R(\theta) \cdot T(-x_f, -y_f) = \begin{bmatrix} \cos\theta & -\sin\theta & x_f(1-\cos\theta) + y_f\sin\theta \\ \sin\theta & \cos\theta & y_f(1-\cos\theta) - x_f\sin\theta \\ 0 & 0 & 1 \end{bmatrix}$$

**Composite Arbitrary Fixed-Point Scaling Matrix:**
$$M_{scale\_pivot} = T(x_f, y_f) \cdot S(s_x, s_y) \cdot T(-x_f, -y_f) = \begin{bmatrix} s_x & 0 & x_f(1 - s_x) \\ 0 & s_y & y_f(1 - s_y) \\ 0 & 0 & 1 \end{bmatrix}$$

> [!example] Solved Composite Transformation Numericals
> **Problem A (Pivot Rotation): Rotate triangle $A(2,1), B(5,1), C(3,3)$ by $90^\circ$ Counter-Clockwise about vertex $A(2, 1)$.**
> - Here $x_f = 2$, $y_f = 1$, $\theta = 90^\circ \implies \cos 90^\circ = 0,\; \sin 90^\circ = 1$.
> - Plug directly into $M_{rot\_pivot} = T(2,1) \cdot R(90^\circ) \cdot T(-2,-1)$:
>   $$M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}$$
> - Multiply all 3 vertices simultaneously as columns `[A B C]`:
>   $$P' = \begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 2 & 5 & 3 \\ 1 & 1 & 3 \\ 1 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 2 & 0 \\ 1 & 4 & 2 \\ 1 & 1 & 1 \end{bmatrix}$$
> - **Result:** $A' = \mathbf{(2, 1)}$ *(pivot stayed fixed!)*, $B' = \mathbf{(2, 4)}$, $C' = \mathbf{(0, 2)}$!
>
> **Problem B (Scaling + Translation Composite): Scale square $(0,0), (2,0), (2,2), (0,2)$ by $s_x=2, s_y=3$ about origin, THEN translate by $(4, 5)$.**
> - Order: Scale FIRST (right), Translate SECOND (left): $M = T(4,5) \cdot S(2,3)$:
>   $$M = \begin{bmatrix} 1 & 0 & 4 \\ 0 & 1 & 5 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 2 & 0 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 4 \\ 0 & 3 & 5 \\ 0 & 0 & 1 \end{bmatrix}$$
> - New vertices: `(4, 5)`, `(8, 5)`, `(8, 11)`, `(4, 11)`. *(Note: Doing `S · T` instead would have scaled the translation `(4,5)` into `(8,15)` — wrong!)*

---

## 2.4 2D Viewing Pipeline & Window-to-Viewport Transformation

![Cohen-Sutherland 9-Region Outcodes & Window-to-Viewport Transformation](assets/cohen_sutherland_and_viewport.png)

### The 2D Viewing Pipeline (`What` $\to$ `Where`)
- **Window (`World Window`):** Rectangular region selected in **World Coordinates (`WC`)** defining **WHAT** part of the infinite scene is visible (`xw_min, xw_max, yw_min, yw_max`).
- **Viewport:** Rectangular area on the physical display screen (`DC` or `NDC`) defining **WHERE** the clipped window appears (`xv_min, xv_max, yv_min, yv_max`).

```mermaid
flowchart LR
    WC["World Coordinates (MC -> WC)"] --> VC["Viewing Coordinates (VRC)"]
    VC --> CLIP["Clip Against Window Boundaries"]
    CLIP --> NVC["Normalized Viewing Coord (NVC)<br>Window-to-Viewport Mapping"]
    NVC --> DC["Device Coordinates (Pixel Screen)"]
```

### Exact Derivation of Window-to-Viewport Mapping
A point $(x_w, y_w)$ inside the Window must sit at the **exact same relative proportional offset** inside the Viewport $(x_v, y_v)$:
$$\frac{x_v - xv_{\min}}{xv_{\max} - xv_{\min}} = \frac{x_w - xw_{\min}}{xw_{\max} - xw_{\min}}, \qquad \frac{y_v - yv_{\min}}{yv_{\max} - yv_{\min}} = \frac{y_w - yw_{\min}}{yw_{\max} - yw_{\min}}$$

Solving for $(x_v, y_v)$ gives:
$$\mathbf{x_v = xv_{\min} + (x_w - xw_{\min}) \cdot s_x}, \qquad \mathbf{y_v = yv_{\min} + (y_w - yw_{\min}) \cdot s_y}$$
where the **Window-to-Viewport Scaling Factors** are:
$$s_x = \frac{xv_{\max} - xv_{\min}}{xw_{\max} - xw_{\min}}, \qquad s_y = \frac{yv_{\max} - yv_{\min}}{yw_{\max} - yw_{\min}}$$

- **Matrix Form (`Translate Window to Origin -> Scale by sx, sy -> Translate to Viewport corner`):**
  $$M_{WV} = T(xv_{\min}, yv_{\min}) \cdot S(s_x, s_y) \cdot T(-xw_{\min}, -yw_{\min})$$
- **Exam Aspect Ratio Trap:** If **$s_x \ne s_y$**, squares turn into stretched rectangles and circles turn into ovals! **Aspect Ratio Preservation** requires $\frac{xv_{\max} - xv_{\min}}{yv_{\max} - yv_{\min}} = \frac{xw_{\max} - xw_{\min}}{yw_{\max} - yw_{\min}}$.

> [!example] Solved Window-to-Viewport Numerical
> **Problem:** Find the Viewport coordinates for a point **$(x_w, y_w) = (30, 60)$** inside a World Window bounded by **$[20, 80] \times [40, 100]$**, mapped onto a screen Viewport of **$[100, 400] \times [50, 200]$**. Check if image distortion occurs.
> **Solution:**
> 1. Calculate scaling factors:
>    $$s_x = \frac{400 - 100}{80 - 20} = \frac{300}{60} = \mathbf{5}, \qquad s_y = \frac{200 - 50}{100 - 40} = \frac{150}{60} = \mathbf{2.5}$$
> 2. Map $(30, 60)$:
>    $$x_v = 100 + (30 - 20) \times 5 = 100 + 50 = \mathbf{150}$$
>    $$y_v = 50 + (60 - 40) \times 2.5 = 50 + 50 = \mathbf{100}$$
> 3. **Viewport Point:** **`(150, 100)`**.
> 4. **Distortion Check:** Since **$s_x (5) \ne s_y (2.5)$** (Window AR = $1:1$, Viewport AR = $2:1$), **YES — horizontal stretching distortion occurs!**

---

## 2.5 Point Clipping & Cohen-Sutherland Line Clipping

### 1. Point Clipping
Point $P(x, y)$ is kept **if and only if** all 4 inequalities hold simultaneously; otherwise discard:
$$xw_{\min} \le x \le xw_{\max} \qquad \text{AND} \qquad yw_{\min} \le y \le yw_{\max}$$

### 2. Cohen-Sutherland Line Clipping Algorithm (4-Bit Outcode Standard)
Rather than solving 4 line-boundary intersections for every segment brute-force, Cohen-Sutherland divides the 2D plane into **9 regions** and assigns each endpoint a **4-bit Outcode `TBRL`** (`Top - Bottom - Right - Left`):
- **Bit 3 (`8` / `1000` - Top):** `1` if **$y > yw_{\max}$**
- **Bit 2 (`4` / `0100` - Bottom):** `1` if **$y < yw_{\min}$**
- **Bit 1 (`2` / `0010` - Right):** `1` if **$x > xw_{\max}$**
- **Bit 0 (`1` / `0001` - Left):** `1` if **$x < xw_{\min}$**

**3 Bitwise Decision Cases (`O1` = outcode of $P_1$, `O2` = outcode of $P_2$):**
1. **Trivial Accept:** **`(O1 | O2) == 0000`** $\implies$ Both endpoints have `0000`; entire segment lies inside window $\implies$ **Keep all, STOP!**
2. **Trivial Reject:** **`(O1 & O2) != 0000`** $\implies$ Bitwise AND shares at least one `1` bit (both points sit on the *same outside side*, e.g. both above Top or both Right of `xw_max`) $\implies$ **Discard entire line, STOP!**
3. **Candidate for Clipping (`O1 != 0` or `O2 != 0`, AND `O1 & O2 == 0`):** Pick an endpoint with non-zero outcode, pick ONE `1`-bit boundary crossed, compute intersection using slope $m = \frac{y_2 - y_1}{x_2 - x_1}$, **replace that outside endpoint with the intersection point**, recompute its outcode, and **loop!**
   - Intersect **Left (`x = xw_min`) or Right (`x = xw_max`)**: $y = y_1 + m(x_{edge} - x_1)$
   - Intersect **Bottom (`y = yw_min`) or Top (`y = yw_max`)**: $x = x_1 + \frac{1}{m}(y_{edge} - y_1)$

> [!example] Solved Cohen-Sutherland Multi-Boundary Clipping Numerical
> **Problem:** Clipping window has opposite corners **$(10, 10)$** and **$(50, 40)$** (`xw_min=10, xw_max=50, yw_min=10, yw_max=40`). Clip line **$P_1(5, 20)$ to $P_2(40, 50)$**, AND test line **$Q_1(55, 5)$ to $Q_2(60, 35)$**.
>
> **Solution:**
> - **Test Line `Q1(55,5) – Q2(60,35)`:**
>   - `Q1`: below `yw_min` (`0100`) & right of `xw_max` (`0010`) $\implies$ `0110`
>   - `Q2`: right of `xw_max` (`0010`) $\implies$ `0010`
>   - Bitwise AND: `0110 & 0010 = 0010 != 0` $\implies$ **Trivial Reject immediately!** *(Zero intersection math needed!)*
>
> - **Clip Line `P1(5,20) – P2(40,50)`:**
>   - **Initial Outcodes (`TBRL`):** `P1(5,20)` has $x < 10 \implies$ **`0001` (Left)**; `P2(40,50)` has $y > 40 \implies$ **`1000` (Top)**.
>   - `O1 | O2 = 1001 != 0` (not trivial accept); `O1 & O2 = 0000` (cannot trivially reject $\implies$ Clip!).
>   - Slope: $m = \frac{50 - 20}{40 - 5} = \frac{30}{35} = \mathbf{\frac{6}{7}}$.
>   - **Iteration 1 (Clip `P1` against Left `x = 10`):**
>     $$y = 20 + \frac{6}{7}(10 - 5) = 20 + \frac{30}{7} \approx \mathbf{24.29}$$
>     Replace $P_1' = \mathbf{(10, 24.29)}$, whose new outcode is **`0000`**.
>   - **Iteration 2 (Now `P1' = 0000`, clip `P2` against Top `y = 40`):**
>     $$x = 40 + \frac{7}{6}(40 - 50) = 40 - \frac{70}{6} = 40 - 11.67 = \mathbf{28.33}$$
>     Replace $P_2' = \mathbf{(28.33, 40)}$, whose new outcode is **`0000`**.
>   - **Iteration 3:** `(O1 | O2) == 0000 | 0000 = 0000` $\implies$ **Trivial Accept!**
> - **Final Visible Clipped Segment:** **`(10, 24.29)` to `(28.33, 40)`**.

> [!info] **Cohen-Sutherland vs. Liang-Barsky Line Clipping (Fast Interview/Exam Comparison)**
> - **Shortcoming of Cohen-Sutherland:** If a diagonal line crosses outside two corners of a box (`1001` to `0110`), Cohen-Sutherland may compute **wasted intersection points** outside the window edge before discovering the line completely misses the box!
> - **Liang-Barsky:** Uses **parametric line equation** $x = x_1 + t\Delta x,\; y = y_1 + t\Delta y$ ($0 \le t \le 1$) and solves 4 fast inequalities $t \cdot p_k \le q_k$ to narrow $[t_1, t_2] \subset [0, 1]$, computing **at most 2 final intersections directly**! Roughly **$2\times$ faster** than Cohen-Sutherland.

---

## 2.6 Polygon Clipping: Sutherland-Hodgman & Weiler-Atherton

### Why Can't We Simply Run Cohen-Sutherland on Each Polygon Edge?
If you clip each edge independently as disconnected lines, corners outside the window are chopped off leaving **gaping open holes** along the window walls instead of a closed fillable polygon! We need **new vertices inserted along the clipping border**.

### Sutherland-Hodgman Polygon Clipping (4-Clipper Pipeline)
Passes the vertex list sequentially through **4 infinite half-plane clippers**:
**`Input Vertices -> [Clip Left] -> [Clip Right] -> [Clip Bottom] -> [Clip Top] -> Output Polygon`**

For each edge from vertex **$S$ (Start)** to **$P$ (End)** against the current boundary, inspect which side `S` and `P` lie on (`In` = inside boundary, `Out` = outside):

| Edge Transition (`S -> P`) | Vertices Appended to Output List | Intuition |
|---|---|---|
| **1. `In -> In`** | **`[P]`** | Both safe; `S` was already handled in previous edge |
| **2. `In -> Out`** | **`[I]`** (intersection only) | Exits window; stop at border intersection `I` |
| **3. `Out -> Out`** | **`Nothing`** (`empty`) | Entirely outside; emit nothing |
| **4. `Out -> In`** | **`[I, P]`** | Enters window! Insert entry border point `I`, then `P` |

> [!example] Solved Sutherland-Hodgman Vertex Trace Numerical
> **Problem:** Triangle has vertices **$A(5, 25),\; B(25, 45),\; C(25, 15)$**. Clip it against the **Left edge (`x_min = 10`)** and **Top edge (`y_max = 40`)** of window $[10, 50] \times [10, 40]$.
>
> **Solution:**
> **Stage 1 — Clip Against Left Boundary (`x >= 10`):** Test cyclic edges `A->B`, `B->C`, `C->A`:
> 1. **`A(5,25) [Out] -> B(25,45) [In]` (`Out->In`):**
>    - Slope $A\to B$: $m = \frac{45-25}{25-5} = 1$. At $x=10$: $y = 25 + 1(10-5) = 30 \implies I_1 = (10, 30)$.
>    - Emit **`I1(10, 30)`** and **`B(25, 45)`**.
> 2. **`B(25,45) [In] -> C(25,15) [In]` (`In->In`):** Emit **`C(25, 15)`**.
> 3. **`C(25,15) [In] -> A(5,25) [Out]` (`In->Out`):**
>    - Slope $C\to A$: $m = \frac{25-15}{5-25} = -0.5$. At $x=10$: $y = 15 - 0.5(10-25) = 22.5 \implies I_2 = (10, 22.5)$.
>    - Emit **`I2(10, 22.5)`**.
> - *Stage 1 Output List (Quad):* `[I1(10,30), B(25,45), C(25,15), I2(10,22.5)]`.
>
> **Stage 2 — Clip Stage 1 Output Against Top Boundary (`y <= 40`):**
> 1. `I1(10,30) [In] -> B(25,45) [Out]` (`In->Out`): $x = 10 + 1(40-30) = 20 \implies$ Emit **`I3(20, 40)`**.
> 2. `B(25,45) [Out] -> C(25,15) [In]` (`Out->In`): Vertical edge $x=25$ crosses $y=40$ at `(25, 40)` $\implies$ Emit **`I4(25, 40)`**, **`C(25, 15)`**.
> 3. `C(25,15) [In] -> I2(10,22.5) [In]` (`In->In`): Emit **`I2(10, 22.5)`**.
> 4. `I2(10,22.5) [In] -> I1(10,30) [In]` (`In->In`): Emit **`I1(10, 30)`**.
> - **Final Clipped Pentagon (`Right` & `Bottom` are trivially inside):** **`(20,40), (25,40), (25,15), (10,22.5), (10,30)`**!

> [!warning] **Major Shortcoming of Sutherland-Hodgman & The Fix (`Weiler-Atherton`)**
> - **Concave Polygon Flaw:** If a **concave** (non-convex) polygon dips outside the window and enters back inside separately, Sutherland-Hodgman connects the two disjoint pieces using **spurious degenerate lines overlapping along the clipping boundary** instead of splitting into 2 clean separate polygons!
> - **Solution — Weiler-Atherton Algorithm:** Follows polygon edges clockwise; whenever an edge exits the window, it **turns right** along the clipping window perimeter instead of continuing straight, cleanly separating disconnected concave islands & polygons with holes!

---

## 2.7 Essential 3D Viewing & Hidden Surface Primer (Exam Bonus)

In case an exam "short note" asks about basic 3D or Hidden Surface Removal (`HSR`):
- **3D Homogeneous Matrices ($4 \times 4$, `(x, y, z, 1)`):** Translation adds $(t_x, t_y, t_z)$ in column 4; Rotation about **Z-axis** keeps `z` fixed (same upper-left $2\times 2$ as 2D!), **X-axis** keeps `x` fixed, **Y-axis** flips signs on off-diagonal `sinθ` (`row 1 col 3 = sinθ, row 3 col 1 = -sinθ`!).
- **Parallel vs. Perspective Projection:**
  - **Parallel (`Orthographic` / `Oblique`):** Projection rays run parallel ($COP = \infty$); preserves exact parallel lengths (used in **CAD engineering blueprints**), looks unnatural (far objects don't shrink).
  - **Perspective:** Rays converge to a finite **Center of Projection (`COP` / eye)**; produces realistic **foreshortening** (size $\propto 1/z$, railroad tracks meet at vanishing points — used in games/cameras!).
- **Hidden Surface Removal (`HSR`):**
  - **Back-Face Culling (Object-space):** Drops polygons facing away using dot product $\vec{N} \cdot \vec{V} > 0$ (cuts ~50% of work!).
  - **Painter's Algorithm (Object-space):** Sort polygons back-to-front by $z$-depth and paint furthest first; **fails on cyclically overlapping triangles!**
  - **Z-Buffer / Depth Buffer (Image-space — Standard GPU!):** Allocates a screen-sized `Z-buffer[x][y]` initialized to $+\infty$ (`far`). Every pixel checks if `z_pixel < Z-buffer[x][y]`; if closer, overwrite pixel color AND depth! Handles arbitrary intersecting surfaces cleanly in $O(1)$ per fragment.

---

# Unit III - Multimedia Systems, RAID, Audio/MIDI & File Formats

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 3.1 Multimedia Systems: Elements, Properties, Color Models & Applications

### A. The 5 Core Elements of Multimedia
1. **Text:** Foundational communication layer — **Plain Text (`ASCII/UTF-8`)**, **Formatted/Rich Text (`RTF/DOCX`)**, and **Hypertext (`HTML` linked nodes)**.
2. **Audio:** Speech narration, music beds, and ambient sound effects (`Discrete PCM waveforms` or `MIDI event streams`).
3. **Static Images / Graphics:** Photographs (`Raster bitmaps`) and diagrams/illustrations (`Vector paths`).
4. **Video:** Photorealistic time-synchronized sequences of continuous frames captured from real cameras (`24–60 fps`).
5. **Animation:** Illusion of motion generated artificially via frame-by-frame sprites, keyframed tweens, or 3D rigs.

### B. Key Properties & Classifications of Multimedia
- **Linear vs. Non-Linear Multimedia:**
  - **Linear:** Flows strictly sequentially start-to-finish with zero viewer control (e.g., cinema movie, TV broadcast, automated lobby kiosk loop).
  - **Non-Linear (`Hypermedia`):** User interactively jumps across branched paths (e.g., websites, video games, LMS quizzes, Blu-ray menus).
- **Discrete (Time-Independent) vs. Continuous (Time-Based) Media:** Text and still images have **spatial dimensions only**; Audio, Video, and Animation require strict **real-time synchronization (`isochronous` delivery)** where late frames break perceptual illusion (`lip-sync error > ±80 ms` becomes jarring!).
- **Multimedia Applications:** E-Learning & Interactive CBT simulations, Telemedicine & Surgical Visualization (`3D MRI`), Entertainment & VFX/Gaming, VR/AR Flight Simulators, E-Commerce (`360°` product views), Video Conferencing.

> [!info] **Color Models Exam Quick-Reference (`RGB` vs `CMYK` vs `HSV` vs `YCbCr`)**
> | Color Model | Model Type & Primaries | Primary Application | Key Exam Conversion / Insight |
> |---|---|---|---|
> | **`RGB`** | **Additive** (`R+G+B = White`; `0,0,0 = Black`) | Emissive screens (Monitors, TVs, Digital Cameras) | `24-bit` = `8` bits per channel $\to 16.7\text{M}$ colors |
> | **`CMYK`** | **Subtractive** (Inks absorb light: Cyan, Magenta, Yellow + **K = Black**) | **Color Printers / Physical Print Media** | $C=1-R,\; M=1-G,\; Y=1-B$; pure `K` added because `C+M+Y` makes muddy brown & wastes pricey ink! |
> | **`HSV / HSL`** | Cylindrical intuitive parameters: **Hue (`0–360°`)**, **Saturation (`purity`)**, **Value/Lightness** | Graphic design UI pickers (Photoshop/Figma) | Separates pure color (`H`) from brightness (`V`) cleanly for artists |
> | **`YCbCr` / `YUV`** | **Luminance (`Y` grayscale intensity)** + **2 Chrominance (`Cb` blue-diff, `Cr` red-diff)** | **JPEG images, MPEG video, Broadcast TV** | Enables **Chroma Subsampling (`4:2:0`)** because human eyes notice brightness loss far more than color blur! |

---

## 3.2 RAID Storage Technology (Levels 0, 1, 2, 3, 4, 5, 6 & 10)

### Why Multimedia Demands RAID (`Redundant Array of Independent Disks`)
Uncompressed HD video streams and multi-user VOD servers saturate single mechanical hard drives (`~150 MB/s`) AND risk catastrophic data loss on single disk crashes. **RAID** binds multiple physical drives into one logical array using **3 mechanisms:**
1. **Striping:** Splits files into sequential blocks across disks simultaneously (`multiplies Read/Write throughput`!).
2. **Mirroring:** Maintains identical duplicates across pairs (`instant failover, zero rebuild math, 50% capacity`).
3. **Parity (`XOR`):** Stores calculated error-recovery bits (**`D1 ⊕ D2 ⊕ D3 = P`**). If *any* 1 disk dies, XORing all surviving drives mathematically reconstructs the dead drive on the fly!

![RAID Storage Levels Architecture](assets/raid_levels_visual.png)

### Complete RAID Level Comparison Matrix (Memorize `Cap`, `Min Disks` & `Faults`!)

| RAID Level | Core Mechanism | Min Disks | Usable Capacity ($N$ equal disks of size $S$) | Fault Tolerance | Read / Write Speed | Real-World Use & Drawback |
|---|---|---|---|---|---|---|
| **RAID 0** | **Data Striping** (No parity, no mirror) | **`2`** | **$N \times S$ (`100%`)** | **`0` disks** (1 crash loses ALL data!) | Fastest Read & Write | Temporary video scratch disks / gaming; **never store irreplaceable data!** |
| **RAID 1** | **Disk Mirroring** | **`2`** | **$(N/2) \times S$ (`50%`)** | **`1` per mirror** | Fast Read ($2\times$), Standard Write ($1\times$) | OS boot drives, small critical databases; **50% space overhead**. |
| **RAID 2** | **Bit-Level Striping + Hamming ECC** | `3+` | Complex (`ECC disks`) | `1` bit-error fixed | Fast transfer, synchronized spindles | **Obsolete** (modern drives have built-in ECC internally). |
| **RAID 3** | **Byte-Level Striping + 1 Dedicated Parity** | **`3`** | **$(N-1) \times S$** | **`1` disk** | Huge sequential reads, poor small random I/O | **Obsolete** for general OS; only historical streaming video archives. |
| **RAID 4** | **Block-Level Striping + 1 Dedicated Parity** | **`3`** | **$(N-1) \times S$** | **`1` disk** | Fast independent reads, **Write Bottleneck!** | Single dedicated parity disk hits **100% bottleneck on random writes** $\implies$ superseded by RAID 5! |
| **RAID 5** | **Block Striping + Distributed Parity** | **`3`** | **$(N-1) \times S$** | **`1` disk** | Very Fast Reads, Moderate Writes (**Write Penalty = `4` I/Os**) | Most popular balanced multimedia file server! *Risk:* Slow rebuild on giant `18 TB` drives can suffer a 2nd failure! |
| **RAID 6** | **Block Striping + Dual Distributed Parity (`P + Q`)** | **`4`** | **$(N-2) \times S$** | **`2` disks simultaneously!** | Fast Reads, Slower Writes (**Write Penalty = `6` I/Os**) | **Enterprise media archives & huge multi-TB arrays** (survives a 2nd disk failure during slow rebuild!). |
| **RAID 10 (`1+0`)** | **Stripe of Mirrors** (Mirror pairs first, then stripe across pairs) | **`4`** (even) | **$(N/2) \times S$ (`50%`)** | **At least `1`** (up to $N/2$ if 1 per pair!) | **Blazing Fast Reads & Writes!** (No parity calculation) | **Mission-critical high-IOPS databases & editing workstations** (best reliability + speed, expensive 50% loss). |

> [!info] **RAID 10 (`1+0`) vs. RAID 01 (`0+1`) — Exam Classic!**
> - **RAID 10 (Stripe of Mirrors):** Better fault tolerance! Losing 1 disk in Mirror Pair A and 1 disk in Mirror Pair B still survives; only losing *both* disks in one pair fails.
> - **RAID 01 (Mirror of Stripes):** Two big RAID 0 stripes mirrored together; losing 1 disk kills the *entire half* stripe, turning redundancy into a single fragile stripe! **Always prefer RAID 10!**

> [!example] Solved RAID Storage Numerical
> **Problem:** A multimedia server holds **$N = 6$ identical `4 TB` SSDs** (`24 TB` raw). Compute (a) Usable Storage Capacity and (b) Max simultaneous disk failures survived under **RAID 0, RAID 5, RAID 6, and RAID 10**.
> **Solution:**
> - **RAID 0:** Usable = $6 \times 4 = \mathbf{24\text{ TB}}$ (`100%`) | Failures = **`0`**
> - **RAID 5:** Usable = $(6 - 1) \times 4 = \mathbf{20\text{ TB}}$ (`83.3%`, parity eats 1 disk) | Failures = **`1`**
> - **RAID 6:** Usable = $(6 - 2) \times 4 = \mathbf{16\text{ TB}}$ (`66.7%`, `P+Q` eat 2 disks) | Failures = **`2`**
> - **RAID 10 (`3 mirrored pairs striped`):** Usable = $(6 / 2) \times 4 = \mathbf{12\text{ TB}}$ (`50%`) | Failures = **Up to `3`** (if strictly 1 per pair; guaranteed `1` minimum!).

---

## 3.3 Digital Audio (Nyquist Theorem) & MIDI Architecture

### A. Analog-to-Digital Conversion (ADC) & Nyquist-Shannon Theorem
1. **Sampling (Discretize Time):** Measures continuous analog sound voltage every $T_s = 1/f_s$ seconds (`Sampling Rate f_s` in `Hz`).
   - **Nyquist-Shannon Sampling Theorem:** To reconstruct a signal with maximum frequency $f_{\max}$ without loss, sampling frequency MUST satisfy:
     $$\mathbf{f_s \ge 2 \cdot f_{\max}}$$
   - *Human Hearing Range:* $20\text{ Hz} – 20\text{ kHz} \implies$ Nyquist minimum = $40\text{ kHz}$ $\implies$ Audio CD standard adds filter headroom at **`44.1 kHz`**.
   - **Aliasing Shortcoming:** If $f_s < 2 f_{\max}$ (undersampling), high frequencies masquerade ("fold back") as distorted phantom low frequencies! Prevented using an **Anti-Aliasing Low-Pass Filter** before ADC.
2. **Quantization (Discretize Amplitude):** Rounds each measured sample height to the nearest discrete step out of $2^b$ levels (`Bit Depth b`: `8-bit` = 256 steps, **`16-bit` = 65,536 steps**, `24-bit` studio).
   - **Signal-to-Quantization Noise Ratio (`SQNR`):** $\approx \mathbf{6.02 \times b + 1.76\text{ dB}}$ (~`98 dB` for 16-bit CD!).
3. **Encoding (`PCM`):** Stores quantized integers continuously as Pulse Code Modulation binary frames.

**Digital Audio File Size & Bitrate Formula:**
$$\text{Bitrate (bps)} = f_s \times b \times C, \qquad \text{File Size (Bytes)} = \frac{f_s \times b \times C \times \text{Duration (sec)}}{8}$$
*(where $f_s$ = sample rate Hz, $b$ = bits/sample, $C$ = channels: `1` Mono, `2` Stereo).*

> [!example] Solved Digital Audio Storage & Nyquist Numerical
> **Problem:** A recording captures **Stereo CD-quality audio (`f_s = 44,100 Hz`, `16-bit`, `2 channels`)** for **3 minutes**. Compute (a) highest audio frequency capturable without aliasing, (b) Bitrate in `kbps`, and (c) Uncompressed file size in `MiB`.
> **Solution:**
> 1. **Nyquist $f_{\max}$:** $f_{\max} \le \frac{44,100}{2} = \mathbf{22,050\text{ Hz}}$ (`22.05 kHz` — exceeds `20 kHz` human hearing!).
> 2. **Bitrate:** $44,100 \times 16 \times 2 = 1,411,200\text{ bps} = \mathbf{1,411.2\text{ kbps}}$.
> 3. **Size (`180 s`):** $\frac{1,411,200 \times 180}{8} = 31,752,000\text{ Bytes} \div 1024^2 \approx \mathbf{30.28\text{ MiB}}$ (`~10.1 MiB/minute`!).

### B. MIDI (Musical Instrument Digital Interface)
- **Key Insight:** A **`.mid` file contains ZERO sound waves!** It stores compact **digital sheet-music event commands** (`Status Byte + Data Bytes`) telling a hardware/software **Synthesizer** *which note to press, how hard, on which instrument, and for how long*!
- **Specs:** Supports **`16` simultaneous channels** (`Channel 10` reserved for Drums in General MIDI), **`128` standardized General MIDI patches (`0–127`)**, `7-bit` pitch (`0–127`, Middle C = `60`), `7-bit` velocity (`0–127`). Core messages: `Note On`, `Note Off`, `Program Change` (switch instrument), `Pitch Bend`, `Control Change`.
- **Hardware Synthesis:** **FM Synthesis** (Frequency Modulation — cheap metallic sound, classic SoundBlaster cards) vs **Wavetable Synthesis** (plays real recorded instrument note snippets from ROM — vastly realistic!).

| Feature | Digital Audio (PCM `.wav`) | MIDI (`.mid`) |
|---|---|---|
| **Data Stored** | Actual recorded acoustic waveform pressure samples | **Symbolic musical instructions** (`Note On, Pitch, Velocity`) |
| **File Size (3 min)** | Huge (**~`30 MB`** uncompressed; `~3 MB` MP3) | **Ultra-tiny (`~10–50 KB` — `1000×` smaller!)** |
| **Can Record Vocals / Speech?** | **YES!** Captures any real-world sound accurately | **NO!** Limited strictly to synthesized musical instrument triggers |
| **Playback Consistency** | **Identical** sound on every computer/speaker | **Varies wildly** depending on end-user's synthesizer/soundbank |
| **Editability** | Hard to isolate one note or swap instrument inside a mix | **Effortless!** Change tempo, transpose pitch, or change Piano $\to$ Violin in 1 click! |

---

## 3.4 Raster Graphics vs. Vector Graphics

| Property | Raster Graphics (Bitmap) | Vector Graphics |
|---|---|---|
| **Core Building Unit** | Rectangular grid of discrete **Pixels (`RGB` color array)** | Mathematical **geometric primitives** (lines, polygons, **Bezier curves** & stroke/fill attributes) |
| **Scaling (`Zooming In`)** | **Resolution-Dependent:** Enlarging shows blocky jagged **pixelation / aliasing**! | **Resolution-Independent:** Infinitely sharp at billboard size or postage-stamp size! |
| **Memory Scaling** | Grows linearly with **pixel resolution** ($\text{W} \times \text{H} \times \text{bpp}$), regardless of scene complexity | Tiny for clean artwork; grows ONLY with **number of shapes/anchor points** |
| **Photorealism** | **Excellent** — natural choice for camera photos, shadows, complex gradients | **Poor** for camera photos (looks illustrated unless thousands of vectors used) |
| **Editing Style** | Pixel-by-pixel brushes, filters (`Photoshop`, `GIMP`) | Object handles & anchor control points (`Illustrator`, `Inkscape`, CAD) |
| **Standard File Formats** | `BMP`, `JPEG`, `PNG`, `GIF`, `TIFF`, `WebP` | `SVG`, `EPS`, `AI`, `PDF` (vector paths), `DXF` (CAD) |

---

## 3.5 Image & Audio File Formats (Comprehensive Exam Matrix)

### A. Essential Image File Formats
| Format | Full Name & Compression | Color Depth & Transparency | Best Real-World Use Case & Flaw |
|---|---|---|---|
| **`BMP`** | **Bitmap** — **Uncompressed** (optional simple RLE) | `1, 4, 8, 24-bit` RGB | Fast OS raw memory storage; **bloated giant files!** |
| **`GIF`** | **Graphics Interchange Format** — **Lossless `LZW`** | **Max `8-bit` (`256` indexed colors!)**; **1-bit binary transparency** + Frame Animation | Simple memes/icons/animated badges; **awful for 24-bit photos** (color banding!). |
| **`PNG`** | **Portable Network Graphics** — **Lossless `Deflate` (`LZ77+Huffman`)** | Up to **`24/48-bit`** True Color + **`8-bit` Alpha Channel** (smooth partial shadows!) | Web logos, UI screenshots, crisp text, transparent overlays; **no native animation** (use APNG/WebP), larger than JPEG for photos. |
| **`JPEG` (`JPG`)** | **Joint Photographic Experts Group** — **Lossy `DCT + Quantization`** | **`24-bit`** (`16.7M` colors); **NO transparency** | Digital camera photographs (`10:1–20:1` shrinkage!); **ringing artifacts on sharp text/diagrams** + generational loss on re-save! |
| **`TIFF`** | **Tagged Image File Format** — **Lossless** (`Uncompressed / LZW / ZIP`) | `1` to `48-bit`, CMYK, Multi-page layers | Print publishing, medical imaging, scanner master archives; huge files, poorly supported in browsers. |
| **`SVG`** | **Scalable Vector Graphics** — **`XML` Text (`Vector`)** | Full CSS/RGBA + DOM interactivity | Responsive web UI icons, logos, charts (`infinitely scalable`); bad for photographs. |
| **`WebP / HEIF`** | Modern Google `WebP` (`VP8`) / Apple `HEVC`-based `HEIF` | `24-bit` + Alpha + Animation (`Lossy` & `Lossless`) | Smaller & sharper than JPEG + PNG (`~25–35%` savings); newer browser/legacy software gaps. |

### B. Essential Audio File Formats
| Format | Compression Type | Technology & Typical Size (`1 min Stereo`) | Best Use Case |
|---|---|---|---|
| **`WAV` / `AIFF`** | **Uncompressed (`Lossless`)** | Raw **PCM** waveform (`~10.1 MB/min` at CD spec) | Master studio recording/editing, Windows/Mac zero-CPU playback. |
| **`FLAC` / `ALAC`** | **Compressed Lossless** | Linear prediction + entropy coding (`~5 MB/min`, `40–50%` smaller, **bit-exact** reconstruction!) | Audiophile archival & high-res streaming. |
| **`MP3`** | **Lossy (`MPEG-1 Audio Layer 3`)** | **Psychoacoustic Perceptual Coding** strips masked/inaudible frequencies (`~1 MB/min` at `128–320 kbps`) | Universal music distribution & legacy players (`10:1` shrinkage!). |
| **`AAC` (`.m4a`)** | **Lossy (`Advanced Audio Coding`)** | Improved filterbanks & TNS over MP3; **higher quality at identical bitrate (`128 kbps`)** | YouTube, Apple iTunes/iOS, Spotify mobile streams, MPEG-4 video soundtracks. |
| **`OGG Vorbis` / `Opus`** | **Open-Source Lossy** | Royalty-free perceptual coding (`Opus` handles ultra-low latency speech + music!) | Discord, WebRTC voice calls (`Opus`), indie game engines (`Ogg`). |

---

# Unit IV - Data, Image & Video Compression Techniques

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 4.1 Compression Foundations: Lossless vs. Lossy & Redundancies

### Why Does Compression Work? (4 Sources of Data Redundancy)
1. **Coding Redundancy:** Assigning equal `8-bit` codes to frequent letters (`'e', ' '` ) and rare letters (`'z', 'q'`) wastes bits *(Removed by **Huffman & Arithmetic** coding!)*.
2. **Spatial / Inter-Pixel Redundancy:** Neighboring pixels on a blue sky or text page look nearly identical *(Removed by **RLE, 2D DCT, Prediction**!)*.
3. **Temporal Redundancy:** Adjacent frames in a 30 fps video share ~`95%` identical background *(Removed by **MPEG Motion Compensation**!)*.
4. **Psychovisual / Psychoacoustic Redundancy:** Human eyes ignore subtle high-frequency chroma detail; human ears miss quiet frequencies masked next to loud sounds *(Exploited by **Lossy JPEG & MP3 quantization**!)*.

**Core Compression Formulas:**
$$\text{Compression Ratio (CR)} = \frac{\text{Uncompressed Size}}{\text{Compressed Size}}, \qquad \text{Space Saving (\%)} = \left(1 - \frac{1}{\text{CR}}\right) \times 100\%$$
$$\text{Shannon Entropy: } H = -\sum_{i=1}^{n} p_i \log_2(p_i) \text{ bits/symbol}, \qquad \text{Coding Efficiency: } \eta = \frac{H}{L_{\text{avg}}} \times 100\%$$

| Criterion | Lossless Compression | Lossy Compression |
|---|---|---|
| **Reconstruction** | **Bit-for-bit identical** ($100\%$ original data recovered) | **Approximation only** — discarded details are permanently lost! |
| **Typical CR Ratio** | Modest (**`1.5 : 1` to `3 : 1`**; higher on sparse data) | Massive (**`10 : 1` to `100 : 1+`**) |
| **Core Algorithms** | `RLE`, `Huffman (Static/Dynamic)`, `Arithmetic`, `LZW`, `LZ77/Deflate` | `JPEG (DCT)`, `MPEG / H.264`, `MP3 / AAC` |
| **Mandatory Domain** | **Source code, `.zip`, bank databases, medical scans, text** | **Photos, streaming video (`Netflix`), VoIP audio (`Spotify`)** |

---

## 4.2 Run Length Encoding (RLE)

### How RLE Works & The Worst-Case Expansion Trap
Replaces consecutive repeating identical symbols (**"runs"**) with a single pair **`(Count, Symbol)`**!
- **Pros:** Trivial $O(N)$ hardware/CPU simplicity, **lossless**, huge ratios on solid-color graphics, scanned black-and-white fax sheets (`CCITT`), and sparse zeros after JPEG Zigzag!
- **Shortcoming (`Worst Case = 2× Data Expansion!`):** If characters alternate continuously (`"ABCDEF"` $\implies$ `"1A1B1C1D1E1F"`), a `6-char` string balloons into `12 chars` (`CR = 0.5` — twice as big!!). *(Control/PackBits RLE prevents this using negative counts for unrepeated literal runs!)*

> [!example] Solved RLE Numericals (Text + Binary Scanline)
> **Problem A:** Compress string **`"AAAAABBBCCCCCCCCDDDDAA"`** (`22` chars = `22 Bytes` at 1 byte/char) using `(Count, Char)` where each run takes 2 characters (`e.g., 5A`). Calculate **CR** and **Space Saving**.
> - Encoded stream: **`5A3B8C4D2A`** (`10` chars = `10 Bytes`).
> - $\text{CR} = \frac{22}{10} = \mathbf{2.2 : 1}$, $\quad \text{Saving} = \left(1 - \frac{10}{22}\right) \times 100\% = \mathbf{54.55\%}$.
>
> **Problem B (Binary Bitonal RLE):** Compress 32-bit monochrome scanline **`00000000 111111111111 000000 111111`** (`8 zeros, 12 ones, 6 zeros, 6 ones`) using `5-bit` run counters starting with `0`-run count:
> - Runs = `8, 12, 6, 6` $\to$ 4 numbers $\times 5\text{ bits} = 20\text{ bits}$ (`01000 01100 00110 00110`) vs `32 bits` raw $\implies \text{CR} = 32/20 = \mathbf{1.6 : 1}$!

---

## 4.3 Static Huffman Coding

![Static Huffman Tree & Arithmetic Coding Intervals](assets/huffman_and_arithmetic_visual.png)

### Core Intuition & Prefix Property
Instead of fixed-width codes (`e.g. 3 bits` per symbol for 6 characters), Huffman builds an optimal **Variable-Length Prefix-Free Binary Tree** bottom-up: **most frequent symbols get shortest bitstrings** near the root; **rarest symbols sink deepest**.
- **Critical Prefix Property:** **NO codeword is a prefix of any other codeword!** Because leaves sit exclusively at tree ends, the decoder streams bits continuously and decodes *instantaneously* without needing separator symbols (`0`, `101`, `100`, `111`, `1101`, `1100` never collide!).

**Step-by-Step Construction Algorithm:**
1. List every symbol as a leaf node sorted ascending by frequency/probability.
2. **Merge the two lowest-frequency nodes** into a new internal node whose weight = sum of children.
3. Reinsert merged node and repeat Step 2 until **1 root node (`total weight`)** remains.
4. Label left edges **`0`**, right edges **`1`** (or reverse consistently), and read Root $\to$ Leaf paths!

> [!example] Solved Static Huffman Coding Numerical (Complete Entropy & Efficiency Check)
> **Problem:** Given 6 characters with frequencies out of `100`: **`A:45, B:13, C:12, D:16, E:9, F:5`** *(see Figure 7A above!)*.
> Find: (1) Huffman codes, (2) Fixed-length vs Huffman bits, (3) Entropy $H$, and (4) Coding Efficiency $\eta$.
>
> **Solution:**
> 1. **Bottom-Up Tree Merges (`Left=0` smaller/first, `Right=1` larger/second):**
>    - Sorted initial: `F(5), E(9), C(12), B(13), D(16), A(45)`
>    - Merge `F(5) + E(9) = 14` $\implies$ remaining `{C(12), B(13), [14], D(16), A(45)}`
>    - Merge `C(12) + B(13) = 25` $\implies$ remaining `{[14], D(16), [25], A(45)}`
>    - Merge `[14] + D(16) = 30` $\implies$ remaining `{[25], [30], A(45)}`
>    - Merge `[25] + [30] = 55` $\implies$ remaining `{A(45), [55]}`
>    - Final Root Merge `A(45) + [55] = 100`!
>
> 2. **Codes, Lengths & Bit Calculation Table:**
>
> | Symbol | Freq ($f_i$) | Prob ($p_i$) | Huffman Code | Code Length ($l_i$) | Total Bits ($f_i \times l_i$) |
> |---|---|---|---|---|---|
> | **A** | `45` | `0.45` | **`0`** | `1` bit | `45` |
> | **C** | `12` | `0.12` | **`100`** | `3` bits | `36` |
> | **B** | `13` | `0.13` | **`101`** | `3` bits | `39` |
> | **D** | `16` | `0.16` | **`111`** | `3` bits | `48` |
> | **F** | `5` | `0.05` | **`1100`** | `4` bits | `20` |
> | **E** | `9` | `0.09` | **`1101`** | `4` bits | `36` |
> | **Total** | **`100`** | **`1.00`** | — | **Avg $L_{avg} = 2.24$** | **`224` bits** |
>
> 3. **Savings vs. Fixed-Length (`6 symbols => ceil(log2 6) = 3 bits/char = 300 bits`):**
>    - **CR** $= 300 / 224 = \mathbf{1.339 : 1}$, $\quad$ **Saving** $= (300 - 224) / 300 = \mathbf{25.33\%}$.
> 4. **Shannon Entropy ($H$) & Efficiency ($\eta$):**
>    $$H = -(0.45\log_2 0.45 + 0.13\log_2 0.13 + 0.12\log_2 0.12 + 0.16\log_2 0.16 + 0.09\log_2 0.09 + 0.05\log_2 0.05) \approx \mathbf{2.220\text{ bits/sym}}$$
>    $$\eta = \frac{H}{L_{avg}} = \frac{2.220}{2.240} \times 100\% = \mathbf{99.1\%}!$$

> [!warning] **3 Shortcomings of Static Huffman (Forcing Dynamic Huffman & Arithmetic)**
> 1. **Requires 2 Passes:** Must read the entire file once just to count frequencies before emitting a single compressed bit (impossible for live audio/network streaming!).
> 2. **Header Overhead:** Decoder needs the frequency table or serialized tree prepended (`hurts short files!`).
> 3. **Integer-Bit Floor (`>= 1 bit/symbol`):** Cannot emit fractional bits! Even if symbol `A` occurs `95%` of the time ($H \approx 0.286\text{ bits/sym}$), Huffman still charges **`1` full bit/symbol** (`CR` collapses toward `3.5×` worse than theoretical limit!).

---

## 4.4 Dynamic (Adaptive) Huffman Coding (FGK Algorithm)

### How One-Pass Dynamic Huffman Works (`Faller-Gallager-Knuth` & `Vitter`)
Instead of scanning the file twice, **Encoder & Decoder start with an identical empty tree containing a single `NYT` (`Not Yet Transmitted`, weight = `0`) node** and update the tree **character-by-character synchronously** in 1 real-time streaming pass!

**Two Golden Tree Invariants (The Sibling Property):**
1. **Node Ordering (`Bottom-to-Top, Left-to-Right`):** Every node gets an integer number ($M$ at root down to $1$ at lowest left leaf). Moving strictly up levels and left $\to$ right, **node weights MUST be monotonically non-decreasing**!
2. **Block Swap Rule:** Before incrementing a node's weight, check if another node in the **same weight block** has a **higher node number** (excluding its direct parent). If so, **SWAP those two subtrees**, THEN increment weight!

**Dynamic Encoding Algorithm (`2` Cases Per Incoming Character `c`):**
- **Case A (`c` is NEW — never seen before):**
  1. Transmit **`Code(NYT)`** + **`Fixed_Initial_Code(c)`** *(e.g. `5-bit` or `8-bit ASCII` — the first and only time `c` is sent raw!)*.
  2. Split old `NYT` node into `[Left = New NYT (wt 0), Right = Leaf 'c' (wt 1)]`, giving the parent internal node weight `1`, and walk upward applying the **Swap & Increment** rule!
- **Case B (`c` is ALREADY in the tree):**
  1. Transmit **`Current Tree Code(c)`** (`root -> leaf c` path).
  2. Run **Update Procedure** starting at `Leaf(c)`: swap with highest-numbered same-weight node (if not parent), increment weight by `+1`, move to parent, repeat to Root!

> [!example] Solved Adaptive Huffman Step-by-Step Trace: Encode `"A B R A"`
> *(Assume 5-bit fixed initial alphabet codes: `A=00000`, `B=00001`, `R=10001`, starting Root `NYT#51 (wt 0)`):*
> 1. **Read `'A'` (NEW!):**
>    - Initially tree has only `NYT` (`code = empty ""`). Transmit **`00000`** (fixed `A`).
>    - Split `NYT` into Root `#51(wt=1)` with Left `NYT#49(wt=0)` (code `0`) and Right `A#50(wt=1)` (code `1`).
> 2. **Read `'B'` (NEW!):**
>    - Current `Code(NYT) = 0`. Transmit **`0`** + **`00001`** (fixed `B`).
>    - Split `NYT#49` into internal node `#49(wt=1)` (`Left: NYT#47(0)`, `Right: B#48(1)`).
>    - Walk up: parent `#49(wt=1)` jumps Root `#51(wt=1 -> 2)`. *(Block weights `#47(0) < #48(1) < #49(1) = #50(1) < #51(2)` — non-decreasing, NO swap needed!)*
> 3. **Read `'R'` (NEW!):**
>    - Current `Code(NYT) = 00`. Transmit **`00`** + **`10001`** (fixed `R`).
>    - Split `NYT#47` into `#47(1)` (`Left: NYT(0)`, `Right: R(1)`), walk up updating parent `#49(1->2)` and Root `#51(2->3)`. *(Check weight invariant: `#47(1), #48(1), #49(2), #50(1)` — WHOA! `#49(2)` > `#50(1)`! Swap `#49` with `#50` (`A`) OR increment `#49` after checking block — actually `#49`'s sibling is `A#50(1)`, so before incrementing `#49` from `1 -> 2`, **`#50` has highest number in block `wt=1`** $\implies$ **SWAP `#49` and `A#50`!** Now `A` moves to left (`#49`, wt 1) and subtree `#50` moves to right (`#50`, wt `1->2`), Root `#51(3)`!)*
> 4. **Read `'A'` (SEEN!):**
>    - `A` is now Left child of Root (`#49`) $\implies$ Transmit **`0`** (`1` bit only!) and update `A`'s weight (`1 -> 2`)!

### Static vs. Dynamic Huffman Comparison
| Axis | Static Huffman | Dynamic / Adaptive Huffman (FGK / Vitter) |
|---|---|---|
| **Passes Required** | **2 Passes** (count first, encode second) | **1 Pass** (real-time streaming) |
| **Tree / Table Transmission** | Must store frequency table/tree in header | **Zero tree header needed!** Decoder mirrors updates live |
| **Speed & Complexity** | Fast encoding & decoding; tiny memory | Slower (dynamic tree swaps per character!) |
| **Compression on Changing Data** | Optimal for fixed global frequencies, bad if text statistics shift mid-file | Adapts cleanly to local shifts inside huge files (`e.g. code + prose`); slight extra cost if tiny file + frequent swaps! |

---

## 4.5 Arithmetic Coding

### Core Concept (Why It Beats Huffman Toward Exact Shannon Entropy)
Huffman locks every symbol to an **integer** number of bits ($\ge 1$). **Arithmetic Coding** maps an **entire variable-length string** onto ONE single half-open interval **$[L, H) \subset [0.0, 1.0)$**! High-probability symbols shrink the interval less (paying `< 1` fractional bit per letter!), while rare symbols slice off a narrow sub-interval!

**Exact Recursive Equations:**
Given cumulative symbol probability bounds $[\text{Low}(S),\; \text{High}(S))$ inside $[0, 1)$:
$$\text{Width} = H - L$$
$$L_{\text{new}} = L + \text{Width} \times \text{Low}(S), \qquad H_{\text{new}} = L + \text{Width} \times \text{High}(S)$$

> [!example] Solved Arithmetic Coding Numerical — Encode & Decode `"CAEE"` (`Figure 7B`)
> **Setup:** Alphabet probabilities: **`A: 0.2 [0.0, 0.2)`**, **`B: 0.1 [0.2, 0.3)`**, **`C: 0.2 [0.3, 0.5)`**, **`D: 0.2 [0.5, 0.7)`**, **`E: 0.3 [0.7, 1.0)`**.
>
> **PART 1 — ENCODE `"CAEE"` (Start `[L, H) = [0.0, 1.0)`, Width = `1.0`):**
>
> | Step & Char | $[L, H)$ Entering | Width ($H-L$) | $[\text{Low}(S), \text{High}(S))$ | New $L = L + W\cdot\text{Low}$ | New $H = L + W\cdot\text{High}$ | Resulting $[L, H)$ |
> |---|---|---|---|---|---|---|
> | **1. `'C'`** | `[0.0, 1.0)` | `1.0` | `[0.3, 0.5)` | `0.0 + 1.0(0.3) = 0.3` | `0.0 + 1.0(0.5) = 0.5` | **`[0.3, 0.5)`** |
> | **2. `'A'`** | `[0.3, 0.5)` | `0.2` | `[0.0, 0.2)` | `0.3 + 0.2(0.0) = 0.30` | `0.3 + 0.2(0.2) = 0.34` | **`[0.30, 0.34)`** |
> | **3. `'E'`** | `[0.30, 0.34)` | `0.04` | `[0.7, 1.0)` | `0.30 + 0.04(0.7) = 0.328` | `0.30 + 0.04(1.0) = 0.340` | **`[0.328, 0.340)`** |
> | **4. `'E'`** | `[0.328, 0.340)` | `0.012` | `[0.7, 1.0)` | `0.328 + 0.012(0.7) = 0.3364` | `0.328 + 0.012(1.0) = 0.3400` | **`[0.3364, 0.3400)`** |
>
> - Any real number inside **`[0.3364, 0.3400)`** uniquely encodes `"CAEE"`! Pick Tag = **`0.338`** *(and transmit length `N = 4` or `EOF`)*.
>
> **PART 2 — DECODE Tag `v = 0.338` (Knowing `N = 4` symbols):**
> At each step, match `v` against cumulative intervals `[0..1)`, emit symbol $S$, then normalize **$v_{\text{next}} = \frac{v - \text{Low}(S)}{\text{High}(S) - \text{Low}(S)}$**:
> 1. `v = 0.338` lies inside `[0.3, 0.5)` $\implies$ Emit **`'C'`**. Normalize: $v = \frac{0.338 - 0.3}{0.2} = \mathbf{0.19}$.
> 2. `v = 0.19` lies inside `[0.0, 0.2)` $\implies$ Emit **`'A'`**. Normalize: $v = \frac{0.19 - 0.0}{0.2} = \mathbf{0.95}$.
> 3. `v = 0.95` lies inside `[0.7, 1.0)` $\implies$ Emit **`'E'`**. Normalize: $v = \frac{0.95 - 0.7}{0.3} = \mathbf{0.8333\dots}$.
> 4. `v = 0.8333` lies inside `[0.7, 1.0)` $\implies$ Emit **`'E'`**. Count = `4` $\implies$ **STOP! Decoded: `"CAEE"`!**

- **Practical Challenges:** Finite CPU floats underflow after ~15 characters (fixed by `E1/E2/E3` integer bit-renormalization shifting matched leading MSBs out incrementally!) + Decoder must be told **when to stop** (`message length` or explicit `EOF` symbol).

---

## 4.6 JPEG Image Compression Standard

![JPEG 8x8 Zigzag Order & Polygon Shading Comparison](assets/jpeg_zigzag_and_shading.png)

### Complete 6-Step Baseline JPEG Pipeline
```mermaid
flowchart LR
    RGB["1. RGB Image"] --> YCC["2. Convert to YCbCr +<br>4:2:0 Chroma Subsampling"]
    YCC --> BLK["3. Split into 8×8 Blocks +<br>Level Shift (-128)"]
    BLK --> DCT["4. 2D Forward DCT<br>(1 DC + 63 AC coeffs)"]
    DCT --> QUANT["5. QUANTIZATION<br>round(F / Q) — LOSSY STEP!"]
    QUANT --> ENT["6. Zigzag Scan + DPCM(DC)<br>+ RLE(AC Zeros) + Huffman"]
```

1. **Color Space Conversion (`RGB -> YCbCr`):** Separates brightness (**`Y` Luminance**) from color (**`Cb, Cr` Chrominance**).
2. **Chroma Subsampling (`4:2:0`):** Human retina has ~`20×` more brightness rods than color cones! Keeping full `Y` while subsampling `Cb` and `Cr` by `2×` horizontally & vertically (**1 chroma pixel per `2×2` `Y` block**) immediately reduces raw image data by **$50\%$** *before even running DCT!*
3. **Blocking & Level Shift (`-128`):** Splits each channel into **`8 × 8` tiles** and subtracts **`128`** from unsigned `[0..255]` pixels to center around zero (`[-128..+127]`).
4. **2D Forward DCT (`FDCT`):** Transforms the `8×8` spatial pixel grid into **64 spatial frequency weights** *(completely lossless except tiny rounding!)*:
   - **`(0, 0)` Top-Left (`DC Coefficient`):** Average brightness/color of all 64 pixels (`largest value`).
   - **Other 63 Cells (`AC Coefficients`):** Progressively higher horizontal/vertical oscillations moving toward `(7, 7)` bottom-right!
5. **Quantization (`THE PRIMARY LOSSY STEP!`):** Every coefficient is divided by an integer entry from a perceptually tuned **`8×8 Quantization Table Q(u,v)`** and **rounded**:
   $$F_q(u, v) = \text{round}\!\left(\frac{F(u, v)}{Q(u, v)}\right)$$
   - `Q(u,v)` has **tiny divisors** (`~10–16`) at top-left (preserving crucial smooth detail!) and **huge divisors** (`~80–120`) at bottom-right, crushing tiny high-frequency noise strictly to **`0`**! *(Lowering JPEG Quality slider multiplies `Q` higher = smaller file + more `blockiness`!)*
6. **Zigzag Scan & Entropy Coding:**
   - **Zigzag Traversal (`Figure 8A`):** Reads the `8×8` block diagonally (`DC, 1, 2, ... 63`) so all newly created high-frequency **`0`s cluster into ONE long trailing zero-run**!
   - **`DC` uses `DPCM`:** Encodes difference $DC_i - DC_{i-1}$ from left neighbor block.
   - **`AC` uses `RLE + Huffman`:** Encodes `(Run of zeros before nonzero coeff, Size/Amplitude)` followed by an **`EOB` (`End of Block`)** token whenever the rest of the diagonal is all zeros!

> [!example] Solved JPEG Numericals (Subsampling Savings + Quantization & Zigzag)
> **Problem A:** A `1024 × 1024` `24-bit` RGB image (`3 Bytes/px = 3,145,728 Bytes`) undergoes `4:2:0` Chroma Subsampling. How many total color samples remain (`Compression Ratio` from subsampling alone)?
> - `Y` samples: $1024 \times 1024 = 1,048,576$.
> - `Cb` + `Cr` samples each at $1/4$ resolution ($512 \times 512$): $2 \times 262,144 = 524,288$.
> - Total bytes = $1,048,576 + 524,288 = \mathbf{1,572,864\text{ Bytes}}$ ($\text{CR} = \mathbf{2.0 : 1}$, `50%` saved!).
>
> **Problem B:** Suppose the top-left `3×3` corner of a DCT block is `[[640, 22, 4], [18, 9, 2], [3, 1, 0]]` and Quantization matrix corner `Q` is `[[16, 11, 10], [12, 12, 14], [14, 13, 16]]`. Find quantized values & zigzag stream:
> - Divide & `round()`: `F_q = [[40, 2, 0], [2, 1, 0], [0, 0, 0]]`! *(e.g. `18/12 = 1.5 -> 2`; `9/12 = 0.75 -> 1`; `4/10 = 0.4 -> 0`)*
> - **Zigzag Readout:** `DC=40`, then `2, 2, 0, 1, 0, 0, 0, 0` $\implies$ `AC` tokens `(0,2), (0,2), (1,1), EOB`! All trailing zeros disappear cleanly!

---

## 4.7 MPEG Video Compression Standard

Why doesn't video just compress 30 standalone JPEGs per second (`MJPEG`)? Because successive frames separated by `33 ms` share **massive Temporal Redundancy**!

### The 3 MPEG Frame Types & Group of Pictures (`GOP`)
1. **`I-Frame` (Intra-coded Frame):** Compressed independently like a standalone JPEG (`spatial only`). Slowest compression, largest bytes, acts as **seekable synchronization anchor**!
2. **`P-Frame` (Forward-Predicted Frame):** Divides frame into **`16 × 16` Macroblocks** and searches the **previous `I` or `P` frame** for a matching patch within a search window:
   - Records a **Motion Vector `(dx, dy)`** (`Motion Estimation`) + subtracts the shifted block to get a sparse **`Residual Error`** (`Motion Compensation`), then DCT-compresses the tiny residual! (`~2–3×` smaller than `I`).
3. **`B-Frame` (Bi-directionally Predicted Frame):** Compares against **BOTH past AND future `I`/`P` frames**, keeping forward/backward/averaged best match! **Smallest size (`5–10×` smaller than `I`)**, highest buffer latency, **cannot act as reference for other frames** (prevents error accumulation in MPEG-1/2).

> [!warning] **#1 MPEG Exam Question — Display Order vs. Transmission (`Decoding`) Order!**
> Suppose a `GOP` has **Display Order**: `I1  B2  B3  P4  B5  B6  P7`
> - Can the decoder decode **`B2`** before receiving **`P4`**? **NO!** Because `B2` depends bi-directionally on BOTH `I1` and the *future* frame `P4`!
> - Therefore, the encoder MUST reorder frames in the bitstream into **Transmission / Decoding Order**:
>   $$\mathbf{I_1 \;\; P_4 \;\; B_2 \;\; B_3 \;\; P_7 \;\; B_5 \;\; B_6}$$
>   *(Always transmit/decode every anchor `I` or `P` **BEFORE** the `B`-frames trapped between them!)*

| Standard | Era & Flagship Target | Key Architecture Highlights |
|---|---|---|
| **`MPEG-1`** | `1993` — Video CD (`VCD`), `1.5 Mbps`, **`MP3` audio** | Progressive `352×240` (`SIF`), `I/P/B` frames |
| **`MPEG-2`** | `1995` — **DVD, Digital TV (`DVB`), Blu-ray**, `4–15 Mbps` | Added **Interlaced video** support & `HD` resolutions |
| **`MPEG-4` (`Part 2` / `H.264 AVC`)** | Web video, YouTube, HD Streaming (`Part 10 = H.264`) | Object-based scenes (`Part 2`); `4×4` transforms, multi-frame refs, **CABAC arithmetic coding** (`H.264` cuts bitrate `50%` vs MPEG-2!) |
| **`HEVC` (`H.265` / `MPEG-H`)** | **4K / 8K UHD Streaming** | Variable Coding Tree Units up to `64×64`; `50%` smaller than `H.264`! |

---

# Unit V - Multimedia Authoring Tools, Animation & Rendering

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 5.1 Multimedia Authoring Tools & Paradigms

A **Multimedia Authoring Tool** provides the unified software framework (`Authoring System`) that imports text, audio, vector/raster art, video, and scripts to assemble interactive applications without coding low-level OS drivers from scratch.

**Core Required Features:** Visual **Editing & Organizing** (`assets & storyboards`), **Programming/Scripting** (`ActionScript/JS/Lingo`), **Interactivity** (`buttons, branching menus, hotspots`), **Performance Tuning** (`preloading/sync`), and **Cross-Platform Playback** (`standalone EXE/Web runtime`).

| Authoring Paradigm | Mental Model / Structure | Classic Examples | Best Use Case & Tradeoff |
|---|---|---|---|
| **1. Card / Page-Based** | Content arranged as a stack of sequential **cards/pages** linked via hyperlinks & button triggers (`Next, Back, Jump Card 7`). | **Apple HyperCard**, **Asymetrix ToolBook**, PowerPoint | Interactive encyclopedias, tutorials, quiz apps. *Simple to learn, weak for complex synchronized motion!* |
| **2. Icon / Event-Driven Flowchart** | Authors drag **visual logic icons** (`Display, Erase, Decision, Wait, Interaction`) onto a branching flowchart flowline. | **Adobe Authorware**, **IconAuthor** | Computer-Based Training (`CBT`), corporate compliance tests, branching simulators. *Crystal-clear visual logic, awkward for frame-accurate animation.* |
| **3. Time-Based** | Elements sit on horizontal **Timeline tracks** driven frame-by-frame by a moving playhead (`X = time`, `Y = Z-layer`). | **Adobe Animate (`Flash`)**, **Adobe Director** | Cartoons, synchronized music videos, rich game cutscenes, web banners. *Frame-accurate sync; steeper scripting curve for deep app state.* |
| **4. Object-Oriented / Web** | Scene objects encapsulate state, physics, and event listeners cleanly. | **Unity**, **HTML5 + JS** | Modern 3D/VR experiences, cross-browser web apps. |

---

## 5.2 Animation Mechanics: Keyframes, Tweening, Path, Skeleton & Timeline

### A. Physiological Foundations & Frame Rates
- **Persistence of Vision:** Retinal nerve cells hold a light impression briefly (`~40–100 ms`) after the image vanishes, blending rapid snapshots into continuous motion.
- **Phi Phenomenon:** Brain perceives apparent continuous movement between adjacent stationary frames flashed above the critical rate (`> 12–16 fps`).
- **Standard Frame Rates:** **Cinema Film (`24 fps`)**, **PAL TV (`25 fps`)**, **NTSC TV (`29.97 / 30 fps`)**, **Smooth Interactive Games (`60–144 fps`)**, **Traditional Hand-Drawn on 2s (`12 unique drawings/sec`)**.

### B. Keyframe Animation & Tweening (`In-Betweening`)
- **Keyframe Animation:** Master artists/animators define ONLY major extreme milestone poses (**Keyframes**, e.g., Frame `1` arm down, Frame `20` arm up); software automatically synthesizes frames `2..19`.
- **Tweening (Short for *In-Betweening*):** Generating smooth intermediate frames mathematically between two Keyframes:
  - **1. Linear Interpolation (`LERP`) — Motion Tween:** Equal constant step per frame (`robotic uniform speed`):
    $$P(t) = (1 - t)P_0 + t P_1, \qquad t = \frac{f - f_{\text{start}}}{f_{\text{end}} - f_{\text{start}}} \in [0, 1]$$
  - **2. Easing (`Slow-In / Slow-Out`):** Natural objects accelerate and decelerate due to inertia! Remap linear parameter $t$:
    - **Ease-In (Accelerate from rest):** $u = t^2$
    - **Ease-Out (Decelerate to stop):** $u = 1 - (1 - t)^2$
    - **Smoothstep (Ease Both):** $u = 3t^2 - 2t^3$
  - **3. Shape Tween / Morphing:** Interpolates polygon boundary vertices (square $\to$ circle) AND cross-fades texture colors across corresponding control feature points (`used in VFX face transformations!`).

> [!example] Solved Tweening Coordinate Numerical (Linear vs. Ease-In)
> **Problem:** A sprite sits at **$P_0 = (20, 40)$** on **Keyframe `1`** and moves to **$P_1 = (120, 140)$** on **Keyframe `21`**. Compute its exact position on **Frame `6`** under **(a) Linear Tween** and **(b) Quadratic Ease-In (`u = t^2`)**.
> **Solution:**
> 1. Normalized time parameter: $t = \frac{6 - 1}{21 - 1} = \frac{5}{20} = \mathbf{0.25}$.
> 2. **(a) Linear Tween (`LERP`):**
>    $$x = (1 - 0.25)(20) + 0.25(120) = 15 + 30 = \mathbf{45}$$
>    $$y = (1 - 0.25)(40) + 0.25(140) = 30 + 35 = \mathbf{65} \implies \mathbf{(45, 65)}$$
> 3. **(b) Quadratic Ease-In (`u = 0.25^2 = 0.0625`):**
>    $$x = 20 + 0.0625(120 - 20) = \mathbf{26.25}, \qquad y = 40 + 0.0625(140 - 40) = \mathbf{46.25} \implies \mathbf{(26.25, 46.25)}$$
>    *(Notice Ease-In starts softly near `20` before accelerating smoothly!)*

### C. Path Animation vs. Skeleton Animation (`FK` vs. `IK`) & Timeline
- **Path Animation:** Binds an object's pivot onto a continuous parametric curve (**Cubic Bezier / Catmull-Rom Spline**) drawn directly on stage (`Motion Guide`), automatically rotating object orientation tangent to curve curvature (`cars on roads, planets in orbit, camera flythroughs`).
- **Skeleton (Hierarchical Rigged) Animation:** Builds an articulated **tree of parent-child Bones & Joints** (`Pelvis Root -> Spine -> Shoulder -> Elbow -> Wrist`). **Skinning (`Linear Blend Skinning`)** binds 3D mesh vertices via weights so rotating the bone deforms skin smoothly!

| Kinematics Mode | Control Direction | Animator Workflow & Best Use Case | Shortcoming |
|---|---|---|---|
| **Forward Kinematics (`FK`)** | **Parent $\to$ Child** (*Angles $\implies$ End Position*) | Set exact rotation angle of `Shoulder`, then `Elbow`, then `Wrist`. Ideal for **smooth free arcs** (waving, arm swing while running). | Moving a hand slightly forces tedious re-tweaking of every parent joint! **Feet slip on floors!** |
| **Inverse Kinematics (`IK`)** | **End Effector $\to$ Parents** (*Target `(x,y,z)` $\implies$ Solved Angles*) | Pin `Foot` on stair or `Hand` on doorknob; solver automatically computes `Hip + Knee` or `Shoulder + Elbow` angles! | Mathematically heavier; can snap abruptly at **full-extension singularities** (`knee lock`) or flip elbows (`solved via Pole Vectors`). |

- **Timeline Anatomy (Time-Based Tools):**
  - **Playhead:** Scrubbing cursor showing active frame time.
  - **Layers / Tracks:** Separate stacked channels controlling Z-order (`Background, Character, FX, Audio`).
  - **Keyframe (`●`) vs Blank Keyframe (`○`) vs Static Span Frames:** Solid dot initiates new pose/change; spanned frames simply hold or tween until next dot.
  - **Onion Skinning:** Renders faint translucent ghost outlines of `N` previous (`red tint`) and upcoming (`green tint`) frames behind the current pose so artists preserve smooth arcs & timing!

> [!tip] **Bonus Exam Short Note — Essential Animation Principles (Disney)**
> **Squash & Stretch** (volume-preserving bounce weight), **Anticipation** (crouching backward before jumping forward), **Slow-In & Slow-Out** (easing inertia), **Arcs** (organic curves, never robotic straight lines), **Follow-Through & Overlapping Action** (cape/hair keeps drifting after hero halts).

---

## 5.3 Types of Rendering: Real-Time, Surface Shading, Ray Tracing & Radiosity

### 1. Real-Time Rendering vs. Offline (Pre-)Rendering
- **Real-Time Rendering (`Games, VR, CAD Viewports`):** Must render complete complex frames in **$< 16.6\text{ ms}$ (`60+ fps`)** using **GPU Hardware Rasterization + Shader Pipelines** (`Vertex Shader -> Rasterizer -> Pixel Shader + Z-Buffer`) with clever approximations (Shadow Maps, Baked Lightmaps).
- **Offline / Pre-Rendering (`Pixar Films, Architectural VFX`):** Takes seconds to hours per frame on render farms to solve full physics of light transport (**Path Tracing, Caustics, Subsurface Scattering, Volumetrics**) before exporting a finished video file.

### 2. Local Surface Illumination (Phong Reflection Model)
Computes reflected color intensity $I$ at a surface point by summing **3 optical components:**
$$I = \underbrace{k_a I_a}_{\text{Ambient}} + \underbrace{k_d I_l (\vec{N} \cdot \vec{L})}_{\text{Diffuse (Lambertian)}} + \underbrace{k_s I_l (\vec{R} \cdot \vec{V})^n}_{\text{Specular (Shiny Highlight)}}$$
- **Ambient ($k_a I_a$):** Uniform constant room light keeping shadow crevices from turning pitch black.
- **Diffuse ($k_d I_l (\vec{N}\cdot\vec{L})$):** Matte rough scatter equally in all directions, proportional to cosine angle between **Surface Normal $\vec{N}$** and **Light Vector $\vec{L}$**.
- **Specular ($k_s I_l (\vec{R}\cdot\vec{V})^n$):** Mirror-like bright highlight near **Reflected Ray $\vec{R}$** toward **Viewer $\vec{V}$**; **`n` (Shininess Exponent)** tightens spot radius (`n=5` plastic $\to n=200$ polished chrome!). *(Blinn-Phong replaces $\vec{R}\cdot\vec{V}$ with faster Halfway vector $\vec{N}\cdot\vec{H}$!)*

### 3. Polygonal Surface Shading Models (`Flat` vs. `Gouraud` vs. `Phong` — Compare with `Figure 8B`!)

| Feature | Flat (Constant) Shading | Gouraud Shading | Phong Shading |
|---|---|---|---|
| **What Is Computed & Where?** | Normal & Illumination computed **ONCE per polygon facet** | Normals averaged at vertices; illumination computed **at vertices**, then **RGB colors linearly interpolated** across pixels | Vertex normals averaged, then **Normal Vector $\vec{N}$ itself linearly interpolated** per pixel + full illumination solved **per pixel!** |
| **Visual Output** | Boxy polygonal facets; sharp dark/bright bands (**Mach Band Illusion**) | Smooth curved diffuse gradients, zero blocky seams | Ultra-smooth curves **PLUS crisp round specular highlights** (`Figure 8B`)! |
| **Specular Highlight Handling** | Awful (lights up whole polygon uniformly) | **Fails/Distorts!** If highlight lands inside polygon center away from vertices, it vanishes or looks star-shaped! | **Exact!** Captures sharp tiny highlights anywhere inside polygons! |
| **Computational Cost** | Fastest (`1` eval / triangle) | Moderate (`3` vertex evals + cheap intensity lerp) | Heaviest of the 3 (per-pixel vector normalization + dot product power `n`) |

### 4. Global & Photorealistic Rendering Algorithms

| Rendering Technique | Light Physics & Core Mechanism | Iconic Visual Strengths | Key Limitations / Shortcomings |
|---|---|---|---|
| **Scanline Rendering** | Processes screen horizontally top-to-bottom maintaining Sorted Edge Table (`ET`) & Active Edge Table (`AET`). | Much faster than naive ray casting on simple scenes without full Z-buffer RAM. | Only solves local lighting unless layered with passes; awkward on curved/volumetric transparency. |
| **Ray Tracing (Whitted)** | Shoots rays backward from **Camera eye through each pixel**; at hit surface spawns recursive **Shadow**, **Reflection** (`mirror`), and **Refraction** (`Snell glass`) rays! | Pixel-perfect **sharp mirrors, refracting glass/water, crisp shadows**. | Slow (`exponential bounces`); sharp rays miss **soft diffuse indirect lighting** ("color bleeding")! |
| **Path Tracing (Monte Carlo)** | Shoots hundreds/thousands of **stochastic random bounce rays** per pixel solving Kajiya's **Rendering Equation** globally. | Film-grade **photorealism** (soft shadows, caustics, global bounce). | Produces **grainy noise** at low sample counts (needs AI denoisers like OptiX/DLSS RR). |
| **Radiosity** | Divides scene surfaces into finite patches and solves mutual **diffuse energy form factors** between all patch pairs **before rendering**. | Gorgeous **indirect soft shadows & realistic color bleeding** (red wall tints white floor!); **view-independent** (walk around instantly once baked!). | **Completely blind to glossy reflections/refraction** (`diffuse only`) + high mesh memory. |

---

# Unit VI - Master Formula Cheat Sheet & Exam Sprint Drills

[[#Master Navigation Dashboard & 3.5-Hour Exam Sprint Plan|⬆ Back to Dashboard]]

## 6.1 All-in-One End-Sem Formula Sheet (Review in 5 Minutes Before Exam Hall!)

| Unit | Concept / Algorithm | Exact Formula(s) to Memorize |
|---|---|---|
| **Unit I** | **Frame Buffer Size & Bandwidth** | $\text{Size (Bytes)} = \frac{W \times H \times bpp}{8}$, $\quad \text{Bandwidth} = \text{Size} \times f_{\text{refresh}}$ |
| **Unit I** | **DDA Line (`float`)** | $steps = \max(\lvert\Delta x\rvert, \lvert\Delta y\rvert)$, $\; x_{inc} = \frac{\Delta x}{steps},\; y_{inc} = \frac{\Delta y}{steps}$ |
| **Unit I** | **Bresenham Line (`0<m<1`, int)** | $p_0 = 2\Delta y - \Delta x$; if $p_k < 0 \implies y\text{ stays}, p_{k+1}=p_k+2\Delta y$; else $y\text{++}, p_{k+1}=p_k+2\Delta y-2\Delta x$ |
| **Unit I** | **Midpoint Circle** | $p_0 = 1 - r$; if $p_k < 0 \implies y\text{ stays}, p_{k+1}=p_k+2x_{k+1}+1$; else $y\text{--}, p_{k+1}=p_k+2x_{k+1}+1-2y_{k+1}$ |
| **Unit I** | **Bresenham Circle** | $d_0 = 3 - 2r$; if $d_k < 0 \implies y\text{ stays}, d_{k+1}=d_k+4x_k+6$; else $y\text{--}, d_{k+1}=d_k+4(x_k-y_k)+10$ |
| **Unit II** | **2D Rotation (Origin CCW)** | $x' = x\cos\theta - y\sin\theta$, $\quad y' = x\sin\theta + y\cos\theta$ |
| **Unit II** | **Composite Pivot Transform** | $M = T(x_f, y_f) \cdot M_{\text{origin}} \cdot T(-x_f, -y_f)$ *(Column vector order: Right-to-Left!)* |
| **Unit II** | **Window-to-Viewport** | $x_v = xv_{\min} + (x_w - xw_{\min})\frac{xv_{\max}-xv_{\min}}{xw_{\max}-xw_{\min}}$ *(Same for $y_v$; Aspect Preserved iff $s_x = s_y$)* |
| **Unit II** | **Cohen-Sutherland (`TBRL`)** | `T(y>ymax), B(y<ymin), R(x>xmax), L(x<xmin)`; `OR==0` Accept; `AND!=0` Reject; $y = y_1+m(x_e-x_1)$ |
| **Unit III** | **RAID Usable Space (`N` disks)** | `R0: N·S (Fault 0)` \| `R1/R10: (N/2)·S` \| `R5: (N-1)·S (Fault 1)` \| `R6: (N-2)·S (Fault 2)` |
| **Unit III** | **Nyquist & Digital Audio Size** | $f_s \ge 2f_{\max}$; $\quad \text{Bytes} = \frac{f_s \times b \times C \times \text{sec}}{8}$; $\quad \text{SQNR} \approx 6.02b + 1.76\text{ dB}$ |
| **Unit IV** | **CR, Saving %, Entropy $H$** | $CR = \frac{\text{Orig}}{\text{Comp}}$; $\;\text{Save\%}=(1-\frac{1}{CR})100$; $\;H=-\sum p_i\log_2 p_i$; $\;\eta=\frac{H}{L_{\text{avg}}}$ |
| **Unit IV** | **Arithmetic Coding** | $W = H - L$, $\;L_{new} = L + W \cdot \text{Low}(S)$, $\;H_{new} = L + W \cdot \text{High}(S)$ |
| **Unit IV** | **JPEG Quantization** | $F_q(u,v) = \text{round}(F(u,v)/Q(u,v))$ |
| **Unit V** | **Tweening & Phong Illumination** | $P(t) = (1-t)P_0 + tP_1$; $\quad I = k_a I_a + k_d I_l(\vec{N}\cdot\vec{L}) + k_s I_l(\vec{R}\cdot\vec{V})^n$ |

---

## 6.2 25 High-Yield Exam Practice Questions (Solved End-Sem Bank)

Solve these first without scrolling to the solutions block right below! Every numerical mirrors classic 5-to-10 mark End-Sem questions.

### Part A — Unit I & Unit II Questions (`Q1 – Q13`)
1. **Q1 (Hardware Numerical):** Compute Frame Buffer memory (`MiB`) and refresh bandwidth (`MiB/s`) for a **`1920 × 1080` True Color (`32-bit RGBA`) monitor refreshing at `60 Hz`**.
2. **Q2 (CRT & GKS Theory):** Distinguish clearly between (a) **Beam Penetration vs. Shadow Mask CRT**, and (b) **Random Scan vs. Raster Scan displays**. Name the **3 coordinate systems** and **3 logical input modes** in **GKS**.
3. **Q3 (Printers/Plotters/Scanners):** How does a **Laser Printer** transfer an image onto paper (name the 6 steps)? When should you pick a **Flatbed Plotter** over a Drum Plotter? Explain Optical vs Interpolated scanner DPI.
4. **Q4 (DDA Numerical):** Trace pixel coordinates for a line from **`(1, 2)` to `(6, 5)`** using the **DDA algorithm**. Show why DDA slows down compared to Bresenham.
5. **Q5 (Bresenham Line Numerical):** Rasterize a line from **`(10, 10)` to `(18, 15)`** using **Bresenham's Integer Line Algorithm**. Show $p_0$ and all intermediate $p_k$ steps.
6. **Q6 (Midpoint Circle Numerical):** Draw the first octant points of a circle with **center `(0, 0)` and radius `r = 6`** using the **Midpoint Circle Algorithm (`p0 = 1 - r`)**. Then state all 8 symmetric points derived from `(2, 6)`.
7. **Q7 (2D Matrices Concept):** Why are **Homogeneous Coordinates `(x, y, 1)`** mandatory in 2D graphics? Write the $3 \times 3$ matrices for CCW Rotation ($\theta$), Reflection about $y = -x$, and X-Shear ($sh_x = 2$).
8. **Q8 (Composite Rotation Numerical):** Rotate triangle **`A(1, 1), B(4, 1), C(1, 3)`** by **`90°` Counter-Clockwise** about pivot vertex **`A(1, 1)`** using a single composite $3\times 3$ matrix!
9. **Q9 (Reflection Numerical):** Find the final coordinates of point **`P(4, 2)`** after **reflection about the line `y = 2x`**.
10. **Q10 (Window-to-Viewport Numerical):** A World Window spans **`[0, 100] × [0, 50]`** and a Viewport spans **`[10, 210] × [20, 120]`**. Transform **`(40, 25)`** to Viewport coordinates and verify whether aspect ratio distortion occurs.
11. **Q11 (Cohen-Sutherland Numerical):** Clipping window is **`(10, 10)` to `(30, 30)`**. Clip line **`P1(5, 15)` to `P2(25, 35)`** using **Cohen-Sutherland `TBRL` 4-bit outcodes**.
12. **Q12 (Sutherland-Hodgman Theory & Trace):** State the **4 edge transition output rules (`In/Out`)** of Sutherland-Hodgman Polygon Clipping. Explain its exact failure mode on **concave polygons** and which algorithm solves it.
13. **Q13 (3D & Polygon Fill Basics):** Differentiate between **Boundary Fill vs. Flood Fill (`4- vs 8-connected`)** and **Z-Buffer vs. Painter's Algorithm** for Hidden Surface Removal.

### Part B — Units III, IV & V Questions (`Q14 – Q25`)
14. **Q14 (Multimedia & File Formats):** Contrast **Linear vs Non-Linear Multimedia** and **`RGB` vs `CMYK` vs `YCbCr`**. Pick the single best image format (`BMP, GIF, PNG, JPEG, SVG`) for: (a) Transparent website logo, (b) DSLR camera photo, (c) Infinitely scalable company icon.
15. **Q15 (RAID Numerical):** An organization buys **8 drives of `2 TB` each (`16 TB` raw)**. Compute Usable Storage Capacity and simultaneous failure tolerance under **RAID 0, RAID 10, RAID 5, and RAID 6**. Why did **RAID 5 replace RAID 4**?
16. **Q16 (Audio & MIDI Numerical):** Compute minimum sampling frequency (Nyquist) to cleanly record audio up to **`15 kHz`**. Then compute uncompressed file size (`MB`) of **2 minutes of Stereo audio at `48 kHz`, `24-bit` depth**. Why is a `.mid` file of the same song thousands of times smaller?
17. **Q17 (RLE Numerical):** Encode **`"BBBBBBBBBBBBAAAADDDDDDEEEEE"`** (`27` bytes) via RLE (`count+char`) and calculate **Compression Ratio (`CR`)** & **Space Saving %**. Give an input string causing worst-case `2×` RLE expansion.
18. **Q18 (Static Huffman Numerical):** Five symbols have probabilities **`A: 0.40, B: 0.25, C: 0.20, D: 0.10, E: 0.05`**. Construct the Huffman tree, assign prefix-free codes, compute **Average Bits/Symbol (`L_avg`)**, **Shannon Entropy (`H`)**, and **Efficiency ($\eta$)**.
19. **Q19 (Adaptive Huffman Concept):** Explain **NYT (`Not Yet Transmitted`)** and the **Sibling Property** in Dynamic Huffman (`FGK`) coding. What exact bits are transmitted the *very first time* symbol `'Z'` arrives vs. the *second time* `'Z'` arrives?
20. **Q20 (Arithmetic Coding Numerical):** Alphabet has **`P(A)=0.5 [0.0, 0.5), P(B)=0.3 [0.5, 0.8), P(C)=0.2 [0.8, 1.0)`**. Compute the final encoded interval **$[L, H)$** for string **`"BAC"`** and choose a valid decimal tag.
21. **Q21 (JPEG Compression Numerical + Theory):** List all **6 steps** of Baseline JPEG compression and identify which step introduces **permanent data loss**. If an **`800 × 600` `24-bit` RGB image** (`3 B/px`) undergoes **`4:2:0` Chroma Subsampling**, how many total bytes remain before DCT?
22. **Q22 (MPEG Frame Order Numerical):** Explain the differences among **`I`, `P`, and `B` frames**. If video frames display in order **`I1 B2 B3 B4 P5 B6 B7 I8`**, write the exact **Transmission / Decoding Order**.
23. **Q23 (Authoring Tools Theory):** Compare **Card/Page-based**, **Icon/Event-based**, and **Time-based** multimedia authoring paradigms with 1 classic tool and 1 ideal project for each.
24. **Q24 (Tweening & FK/IK Numerical + Theory):** A UI button tweens linearly from **`(50, 100)` at Frame `0`** to **`(250, 200)` at Frame `40`**. Compute its coordinate at **Frame `10`** under Linear (`LERP`) vs Quadratic Ease-In ($t^2$). When should a character rigger prefer **Inverse Kinematics (`IK`)** over **Forward Kinematics (`FK`)**?
25. **Q25 (Rendering & Shading Theory):** Distinguish **Flat, Gouraud, and Phong Shading** based on *what is interpolated* and *specular highlight accuracy*. Compare **Ray Tracing** vs. **Radiosity** on mirrors vs. soft diffuse indirect color bleeding.

---

### Complete Worked Solutions (`Q1 – Q25`)

- **Q1:** Total pixels = $1920 \times 1080 = 2,073,600$. Bytes/px = $32/8 = 4\text{ B}$.
  - Frame Buffer = $2,073,600 \times 4 = 8,294,400\text{ Bytes} \div 1024^2 = \mathbf{7.91\text{ MiB}}$ *(or `8.29 MB` decimal)*.
  - Bandwidth (`60 Hz`) = $7.91 \times 60 = \mathbf{474.61\text{ MiB/sec}}$ (`~3.98 Gbps`).
- **Q2:**
  - *(a) Beam Penetration:* Random-scan, `1` gun, Red/Green layers, voltage speed switches colors $\implies$ only `4` colors, no mask. *Shadow Mask:* Raster-scan, `3` R/G/B guns, perforated metal aperture mask aligning triad phosphor dots $\implies$ `16.7M` colors.
  - *(b) Random Scan:* Vector display commands, beam draws geometry directly, jagged-free crisp lines, bad at shaded photos. *Raster Scan:* Frame buffer bitmap scanned row-by-row every refresh, photorealistic shading, diagonal aliasing unless anti-aliased.
  - *(c) GKS Coordinates:* `WC` (World), `NDC` (Normalized `[0,1]×[0,1]`), `DC` (Device). *Input Modes:* `Request` (blocking wait), `Sample` (instant poll), `Event` (async queue).
- **Q3:** **Laser 6 steps:** `Charge -> Expose (Laser) -> Develop (Toner) -> Transfer -> Fuse (Heat) -> Clean`. **Flatbed vs Drum Plotter:** Pick **Flatbed** when media is rigid/thick (poster board, acrylic, PCB film) that cannot flex around a drum; pick **Drum** for long continuous CAD blueprint rolls. **Optical DPI** is physical hardware sensor cells/inch; **Interpolated DPI** algorithmically guesses filler pixels with zero new detail.
- **Q4 (DDA `(1,2)->(6,5)`):** $\Delta x = 5,\; \Delta y = 3 \implies \text{steps} = 5$, $x_{inc} = 1$, $y_{inc} = 0.6$.
  - `(1, 2)` $\to$ `(2, 2.6)→(2,3)` $\to$ `(3, 3.2)→(3,3)` $\to$ `(4, 3.8)→(4,4)` $\to$ `(5, 4.4)→(5,4)` $\to$ **`(6, 5)`**. *(DDA uses slow float arithmetic & `round()`, drifting on long segments.)*
- **Q5 (Bresenham `(10,10)->(18,15)`):** $\Delta x = 8$, $\Delta y = 5$, $2\Delta y = 10$, $2\Delta y - 2\Delta x = -6$, $p_0 = 2(5) - 8 = \mathbf{2}$.
  - Plot `(10,10)`: `k=0 (p=2>=0) -> (11,11), p=-4`; `k=1 (p=-4<0) -> (12,11), p=6`; `k=2 (p=6>=0) -> (13,12), p=0`; `k=3 (p=0>=0) -> (14,13), p=-6`; `k=4 (p=-6<0) -> (15,13), p=4`; `k=5 (p=4>=0) -> (16,14), p=-2`; `k=6 (p=-2<0) -> (17,14), p=8`; `k=7 (p=8>=0) -> (18,15)`!
- **Q6 (Midpoint Circle `r = 6`, `p0 = 1 - 6 = -5`):**
  - Start `(0,6)`: `p0=-5<0 -> (1,6)`, $p_1=-5+2(1)+1=-2$.
  - `(1,6)`: `p1=-2<0 -> (2,6)`, $p_2=-2+2(2)+1=3$.
  - `(2,6)`: `p2=3>=0 -> (3,5)`, $p_3=3+2(3)+1-2(5)=0$.
  - `(3,5)`: `p3=0>=0 -> (4,4)`, $p_4=0+2(4)+1-2(4)=1$. Next `x=5 > y=4` $\implies$ **STOP!**
  - **Octant 1:** `(0,6), (1,6), (2,6), (3,5), (4,4)`. **8-way symmetry from `(2,6)`:** `(2,6), (-2,6), (2,-6), (-2,-6), (6,2), (-6,2), (6,-2), (-6,-2)`.
- **Q7:** Homogeneous `(x, y, 1)` turns additive Translation into $3\times 3$ matrix multiplication so Translation + Rotation + Scaling chain cleanly into one composite GPU matrix.
  - $R(\theta) = \begin{bmatrix}\cos\theta&-\sin\theta&0\\\sin\theta&\cos\theta&0\\0&0&1\end{bmatrix}$, $\; M_{y=-x} = \begin{bmatrix}0&-1&0\\-1&0&0\\0&0&1\end{bmatrix}$, $\; SH_x(2) = \begin{bmatrix}1&2&0\\0&1&0\\0&0&1\end{bmatrix}$.
- **Q8 (`90°` CCW about `A(1,1)`):** $M = T(1,1)R(90^\circ)T(-1,-1) = \begin{bmatrix}0&-1&2\\1&0&0\\0&0&1\end{bmatrix}$.
  - Multiply `[A B C] = [[1,4,1],[1,1,3],[1,1,1]]`:
    - $A' = (2-1,\; 1) = \mathbf{(1, 1)}$
    - $B' = (2-1,\; 4) = \mathbf{(1, 4)}$
    - $C' = (2-3,\; 1) = \mathbf{(-1, 1)}$
- **Q9 (Reflect `P(4,2)` about `y = 2x`):** Slope $m = 2$, $c = 0 \implies \cos\theta = \frac{1}{\sqrt{5}},\; \sin\theta = \frac{2}{\sqrt{5}}$.
  - Composite $M = R(\theta)\cdot M_x \cdot R(-\theta)$ gives reflection formula across line through origin at angle $\theta$: $\begin{bmatrix}\cos 2\theta & \sin 2\theta & 0 \\ \sin 2\theta & -\cos 2\theta & 0 \\ 0 & 0 & 1\end{bmatrix}$.
  - $\cos 2\theta = \cos^2\theta - \sin^2\theta = \frac{1 - 4}{5} = -0.6$; $\;\sin 2\theta = 2\sin\theta\cos\theta = \frac{4}{5} = 0.8$.
  - $x' = -0.6(4) + 0.8(2) = -2.4 + 1.6 = \mathbf{-0.8}$; $\;y' = 0.8(4) - (-0.6)(2) = 3.2 + 1.2 = \mathbf{4.4} \implies \mathbf{(-0.8, 4.4)}$!
- **Q10 (Window-to-Viewport `(40,25)`):**
  - $s_x = \frac{210-10}{100-0} = 2$, $\; s_y = \frac{120-20}{50-0} = 2$.
  - $x_v = 10 + (40-0)\times 2 = \mathbf{90}$, $\; y_v = 20 + (25-0)\times 2 = \mathbf{70} \implies \mathbf{(90, 70)}$.
  - Distortion? Since **$s_x (2) == s_y (2)$**, **NO distortion** — aspect ratio `2:1` is perfectly preserved!
- **Q11 (Cohen-Sutherland `P1(5,15) – P2(25,35)` in `[10,30]×[10,30]`):**
  - Outcodes (`TBRL`): `P1 = 0001` (Left), `P2 = 1000` (Top). `AND = 0000`, `OR = 1001` $\implies$ Clip! Slope $m = \frac{35-15}{25-5} = 1$.
  - Clip `P1` at Left `x=10`: $y = 15 + 1(10 - 5) = 20 \implies \mathbf{P_1'(10, 20)}$ (`0000`).
  - Clip `P2` at Top `y=30`: $x = 25 + 1(30 - 35) = 20 \implies \mathbf{P_2'(20, 30)}$ (`0000`).
  - Final Clipped Segment: **`(10, 20)` to `(20, 30)`**.
- **Q12:** Rules: **`In->In`: `[P]`; `In->Out`: `[I]`; `Out->Out`: `[]`; `Out->In`: `[I, P]`**. Failure on concave polygons: dipping outside & back in creates **spurious degenerate connecting lines** along the boundary $\implies$ fixed cleanly by **Weiler-Atherton** polygon clipping.
- **Q13:** **Boundary Fill** stops at a single solid `boundary_color`; **Flood Fill** replaces contiguous `old_color` regardless of border colors (`4-connected` = safer against diagonal leaks; `8-connected` fills corners cleanly but can leak across 1px diagonal walls). **Z-Buffer** solves visibility per-pixel in image-space (handles intersecting faces cleanly in RAM); **Painter's** sorts whole polygons in object-space (fails on cyclic overlap!).
- **Q14:** Linear = fixed passive timeline (film/playback) vs Non-Linear = interactive branching hypermedia; `RGB` (additive display), `CMYK` (subtractive print), `YCbCr` (luminance+chroma for JPEG/MPEG). Formats: (a) Transparent logo = **`PNG`** (24-bit + 8-bit Alpha), (b) DSLR photo = **`JPEG`** (DCT lossy), (c) Scalable UI icon = **`SVG`** (XML vector).
- **Q15 (`N=8 × 2 TB = 16 TB`):** `RAID 0` = **16 TB (`0` faults)** | `RAID 10` = **8 TB (`1–4` faults; 1/pair)** | `RAID 5` = **14 TB (`1` fault)** | `RAID 6` = **12 TB (`2` faults)**. **Why R5 replaced R4:** R4 wrote *every* parity bit onto 1 single bottlenecked disk; R5 stripes parity evenly across all disks.
- **Q16 (Audio & MIDI):** Nyquist min $f_s \ge 2 \times 15\text{ kHz} = \mathbf{30\text{ kHz}}$. Size (`48 kHz, 24-bit, 2 ch, 120 s`):
  $$\frac{48,000 \times 24 \times 2 \times 120}{8} = 34,560,000\text{ B} \approx \mathbf{34.56\text{ MB}} \text{ (decimal)} \text{ or } \mathbf{32.96\text{ MiB}}$$
  `.mid` stores compact symbolic **Note On/Off/Pitch/Instrument commands (`KB`)**, NOT continuous raw pressure waveforms!
- **Q17 (RLE):** `12B4A6D5E` (`9` chars vs `27` bytes $\implies \text{CR} = 27/9 = \mathbf{3.0 : 1}$, Saving = **66.67%**). Worst case (`2×` expansion): `"ABCDEF"` $\to$ `"1A1B1C1D1E1F"` (`6 -> 12`).
- **Q18 (Huffman `A:0.40, B:0.25, C:0.20, D:0.10, E:0.05`):**
  - Sorted initial weights: `E(0.05), D(0.10), C(0.20), B(0.25), A(0.40)`. Always merge the two strictly lowest weights:
    1. Merge `E(.05)+D(.10) = [0.15]` $\implies$ `{[0.15], C(.20), B(.25), A(.40)}`
    2. Merge `[0.15]+C(.20) = [0.35]` $\implies$ `{B(.25), [0.35], A(.40)}` *(Notice `B(.25)` is smaller than `[0.35]`!)*
    3. Merge `B(.25)+[0.35] = [0.60]` $\implies$ `{A(.40), [0.60]}`
    4. Merge `A(.40)+[0.60] = 1.00`!
  - Codes (`0`=left/smaller, `1`=right/larger): **`A=0` (1 bit), `B=10` (2 bits), `C=111` (3 bits), `D=1101` (4 bits), `E=1100` (4 bits)**.
  - $L_{\text{avg}} = 0.40(1) + 0.25(2) + 0.20(3) + 0.10(4) + 0.05(4) = 0.40 + 0.50 + 0.60 + 0.40 + 0.20 = \mathbf{2.10\text{ bits/sym}}$!
  - Entropy: $H = -(0.4\log_2 0.4 + 0.25\log_2 0.25 + 0.2\log_2 0.2 + 0.1\log_2 0.1 + 0.05\log_2 0.05) \approx \mathbf{2.041\text{ bits/sym}}$.
  - Efficiency $\eta = 2.041 / 2.10 = \mathbf{97.2\%}$!
- **Q19 (Adaptive Huffman):** `NYT` (`weight=0`) represents all unseen characters. **Sibling Property** guarantees non-decreasing weights bottom-to-top, left-to-right so optimal tree structure stays intact via block swaps. First `'Z'` sends `Code(NYT) + Fixed_Code('Z')` and splits `NYT`; second `'Z'` simply sends the shorter dynamic **tree path code `Code(Z)`**!
- **Q20 (Arithmetic `"BAC"`):**
  - Start `[0.0, 1.0)`, `W=1.0`
  - **`B` `[0.5, 0.8)`:** `[0.5, 0.8)`, `W=0.3`
  - **`A` `[0.0, 0.5)`:** `[0.5 + 0.3(0.0),\; 0.5 + 0.3(0.5)) = [0.50, 0.65)`, `W=0.15`
  - **`C` `[0.8, 1.0)`:** `[0.50 + 0.15(0.8),\; 0.50 + 0.15(1.0)) = \mathbf{[0.62, 0.65)}$. Pick tag = **`0.635`**!
- **Q21 (JPEG):** 6 Steps: `1. RGB->YCbCr`, `2. Chroma Subsampling`, `3. 8×8 Block + (-128 Shift)`, `4. 2D FDCT`, **`5. Quantization (PRIMARY LOSSY STEP!)`**, `6. Zigzag + DPCM(DC) + RLE(AC) + Huffman`.
  - Bytes for `800×600` under `4:2:0`: `Y = 480,000 B`; `Cb = 120,000 B`; `Cr = 120,000 B` $\implies$ Total = **`720,000 Bytes`** (`50%` cut from `1,440,000 B` raw!).
- **Q22 (MPEG):** `I` (independent anchor), `P` (forward motion-predicted from past `I/P`), `B` (bi-directional from past AND future `I/P` — smallest size!).
  - Display: `I1 B2 B3 B4 P5 B6 B7 I8` $\implies$ Transmission/Decoding Order: **`I1 P5 B2 B3 B4 I8 B6 B7`**!
- **Q23:** **Card/Page** (`HyperCard/ToolBook` $\to$ Interactive quizzes/e-books); **Icon/Flowchart** (`Authorware` $\to$ Branching corporate simulations/CBT); **Time-based** (`Adobe Animate/Director` $\to$ Cartoons & synchronized timeline animations).
- **Q24 (Tweening & FK/IK):** `f=10` out of `0..40` gives $t = 10/40 = \mathbf{0.25}$.
  - **Linear (`LERP`):** $x = 50 + 0.25(200) = \mathbf{100}$, $y = 100 + 0.25(100) = \mathbf{125} \implies \mathbf{(100, 125)}$.
  - **Ease-In (`u = t^2 = 0.0625`):** $x = 50 + 0.0625(200) = \mathbf{62.5}$, $y = 100 + 0.0625(100) = \mathbf{106.25} \implies \mathbf{(62.5, 106.25)}$.
  - Pick **Inverse Kinematics (`IK`)** whenever an end-effector (`feet on floor/stairs, hand grabbing ladder`) must stay firmly planted while hip/knee angles solve automatically!
- **Q25:** **Flat** (1 normal/color per polygon $\implies$ faceted Mach bands); **Gouraud** (vertex illumination colors interpolated linearly $\implies$ smooth, loses/distorts sharp specular spots); **Phong** (surface normal vector interpolated per pixel + full illumination per pixel $\implies$ razor-sharp specular highlights!). **Ray Tracing** excels at sharp mirrors, glass refraction, and crisp shadows; **Radiosity** excels at soft diffuse indirect lighting and color bleeding (`red wall tinting white floor`), while remaining completely blind to glossy reflections!
