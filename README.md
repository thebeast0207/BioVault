# 🧬 BioVault — The World's Data, Written in DNA

> **An interactive, browser-based web application to encode, validate, stress-test, and compare DNA data storage in real time.**

![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-v9.3.4-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Oxlint](https://img.shields.io/badge/Linter-Oxlint-00C853?style=flat-square)
![Course](https://img.shields.io/badge/Biology_for_Engineers-Unit_I-1E293B?style=flat-square)

[Overview](#-overview) • [Why DNA Storage?](#-why-dna-data-storage) • [Features & Workflow](#-features--workflow) • [Milestones](#-real-world-dna-storage-milestones) • [Tech Stack](#-technology-stack) • [Getting Started](#-getting-started) • [Roadmap](#-future-roadmap) • [References](#-references)

---

## 📖 Overview

**BioVault** is a single-page, client-side web application built with **React**, **Vite**, and **Tailwind CSS** that bridges molecular biology and computer engineering. Designed to make synthetic Deoxyribonucleic Acid (DNA) data storage intuitive, visual, and testable directly in your browser, BioVault implements a complete four-stage pipeline—**Encode, Validate, Stress-Test, and Compare**—with zero server latency and no login required.

---

## 💡 Why DNA Data Storage?

Humanity creates approximately **2.5 quintillion bytes** of digital data every single day, placing unsustainable physical, financial, and energetic demands on conventional silicon storage infrastructure:

* **Short Lifespan:** Enterprise SSDs and hard disks fail every **5–10 years**, forcing continuous hardware replacement and energy-intensive data migrations.
* **Massive Power Consumption:** Hyperscale data centers occupy city-block-scale footprints and consume megawatts of electricity nonstop for storage maintenance and cooling.
* **Rising E-Waste:** Frequent hardware replacement cycles generate escalating electronic waste that harms the environment.
* **Format Obsolescence:** Magnetic and optical media quickly become unreadable as hardware evolves, whereas human civilization will always maintain the technology to read DNA.

Synthetic DNA solves these bottlenecks by encoding digital bits into four chemical nucleotide bases—**Adenine (`A`)**, **Thymine (`T`)**, **Cytosine (`C`)**, and **Guanine (`G`)**:

| Highlight Metric | DNA Data Storage Advantage |
| :--- | :--- |
| **215 PB / gram** | Theoretical storage density—millions of HD movies in a microscopic speck of DNA |
| **1,000+ Years** | Retention lifespan under cold, dry conditions with **zero electricity** |
| **2,000× Less Energy** | Century-scale passive energy savings compared to enterprise SSDs |

---

## ⚙️ Features & Workflow

```text
┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  Text / File   │ ──▶ │  01. Encoder   │ ──▶ │ 02. Validator  │ ──▶ │ 03. Simulator  │ ──▶ │ 04. Comparator │
│     Input      │     │ 2-Bit → A,T,C,G│     │ GC% & Homopoly │     │ 3× Copy + CRC32│     │ 100-Yr Impact  │
└────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘
```

### 0. Interactive Landing & Live Preview
* **Real-Time Nucleotide Converter:** Type any word or phrase in the hero widget (e.g., `BioVault` → `32 bases`) to watch text transform into color-coded DNA nucleotides instantaneously.
* **Animated Double Helix:** Brings complementary base pairing to life visually alongside key performance metrics (`215 PB/g`, `1,000 yrs`, `2,000×`).
* **Foundational Knowledge Grid:** Six structured cards explain core concepts in plain English—what DNA is, why it stores data, how encoding works, why GC content matters, what homopolymer runs are, and how errors are corrected.

### 1. DNA Encoder & Decoder (`Digital → Molecular`)
* **Deterministic 2-Bit Mapping:** Splits every 8-bit character (1 byte) from typed text or uploaded files into four 2-bit pairs mapped directly to DNA bases:
  * `00` → **A** (Adenine)
  * `01` → **T** (Thymine)
  * `10` → **C** (Cytosine)
  * `11` → **G** (Guanine)
* **Live Sequence Telemetry:** Computes exact character count, bit length, and nucleotide count in real time (e.g., `7 characters = 56 bits = 28 bases`).
* **Lossless Round-Trip Proof:** Includes a **Decode back to text** button to reverse the mapping and prove zero bits were lost, plus one-click clipboard copy functionality.

```text
1. Character: 'A'  ──▶  2. 8-Bit Binary: 01000001  ──▶  3. 2-Bit Pairs: 01 00 00 01  ──▶  4. DNA Bases: T A A T
```

### 2. Lab-Readiness Validator (`Biochemical Safety Screening`)
Not every valid nucleotide string can be reliably synthesized or sequenced in a wet laboratory. The Validator automatically screens sequences from the Encoder against two critical biochemical rules:

* **GC-Content Balance (`40%–60%` Ideal Zone):** Guanine and Cytosine (`G ≡ C`) form three hydrogen bonds, making them stronger than Adenine and Thymine (`A = T`, two hydrogen bonds). Strands with `<40%` GC become thermally unstable, while strands with `>60%` GC tangle during lab reading. BioVault plots the sequence on a green-zone visual meter:

```text
GC Content (%) = [ (N(G) + N(C)) / (N(A) + N(T) + N(C) + N(G)) ] × 100
```

* **Homopolymer Run Scan (`≥ 4` Identical Bases):** Consecutive repetitions of four or more identical nucleotides (e.g., `AAAA` or `GGGG`) cause DNA sequencing machines to miscount strand lengths, introducing insertion/deletion read errors. BioVault flags all runs of length `≥ 4` and reports the longest single-base run.

### 3. Degradation & Error-Correction Simulator (`Fault Tolerance`)
Biological molecules experience chemical decay over centuries. BioVault allows users to stress-test data recovery under simulated molecular damage:

* **Mutation Control Slider:** Injects a configurable number of random point mutations per strand.
* **`3×` Redundancy & Majority-Vote Recovery:** Maintains three independent copies of the DNA sequence and resolves each position via per-index majority voting (two matching bases outvote a random mutation).
* **CRC32 Checksum Verification:** Computes a 32-bit Cyclic Redundancy Check (`CRC32`) to confirm 100% bit-exact message recovery without silent corruption.

```text
Original Strand :  T  A  A  C  T  C
──────────────────────────────────────
Copy 1 (Mutated) :  T  A [G] C  T  C   <-- Point mutation at index 3
Copy 2 (Intact)  :  T  A  A  C  T  C   <-- Uncorrupted copy
Copy 3 (Mutated) :  T  A  A  C [A] C   <-- Point mutation at index 5
──────────────────────────────────────
Majority Vote    :  T  A  A  C  T  C   ✔ 100% Recovered (CRC32 Verified)
```

### 4. Sustainability Comparator (`100-Year Environmental Impact`)
* **Interactive Payload Scaling:** Drag a real-time data-size slider (initialized at `1 TB`) to compare **Synthetic DNA**, **Enterprise SSD**, and **Magnetic Tape** across logarithmic bar charts.
* **Honest Engineering Trade-Off:** Notes that while passive DNA storage uses virtually zero space and power, wet-lab synthesis (writing) and sequencing (reading) still carry high monetary and energy costs today—positioning DNA specifically for century-long cold archives.

| Evaluation Metric (`1 TB` for `100 Years`) | Synthetic DNA | Magnetic Tape | Enterprise SSD |
| :--- | :--- | :--- | :--- |
| **Physical Volume** | 1,000 µm³ | 12.5 cm³ | 12.5 cm³ |
| **Retention Lifespan** | 1,000 years | 30 years | 7 years |
| **100-Year Energy Consumption** | 0.1 kWh | 10 kWh | 200 kWh |
| **Best Use Case** | Century archives | Cold backups | Active computing |

---

## 🧪 Real-World DNA Storage Milestones

* **2012 · Harvard University:** Encoded a 53,000-word book into synthetic DNA.
* **2016 · Microsoft & UW:** Stored 200 MB of data (including an HD music video) in DNA and recovered it with zero errors.
* **2017 · Columbia University:** Achieved a record storage density of **215 PB per gram** using DNA Fountain coding.
* **2020s · DNA Data Storage Alliance:** Global technology leaders formed an industry consortium to establish commercial DNA archival standards.

---

## 🛠️ Technology Stack

| Layer | Technology / Tool | Functional Role in BioVault |
| :--- | :--- | :--- |
| **Frontend Framework** | React | Component-based UI powering the landing overview and four interactive tools |
| **Build Tool & Linter** | Vite (`v9.3.4`) & Oxlint | Rapid development bundling, optimized production builds, and static code analysis |
| **Styling Engine** | Tailwind CSS | Utility-first responsive layout, dark/light visual hierarchy, and color-coded bases |
| **Iconography** | Lucide Icons | Clean vector icons across navigation controls, telemetry cards, and module headers |
| **Client Persistence** | Browser `localStorage` | Instant offline activity history tracking without a backend server or login wall |

---

## 🚀 Getting Started

### Prerequisites
* **Node.js** (`v18.0.0` or higher) and **npm**

### Installation & Local Development

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/biovault.git](https://github.com/your-username/biovault.git)
   cd biovault
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the local development server:**
   ```bash
   npm run dev
   ```

4. **Run static code linting:**
   ```bash
   npx oxlint
   ```

5. **Build for production:**
   ```bash
   npm run build
   ```

---

## 🗺️ Future Roadmap

- [ ] **Automated Sequence Optimization:** Integrate Goldman rotating base codes or deterministic XOR masking to automatically eliminate homopolymers and balance GC content within `40%–60%`.
- [ ] **Standard Bioinformatics Export (`.FASTA`):** Download validated nucleotide strands in `.FASTA` format alongside support for arbitrary binary file uploads (`.png`, `.json`, `.pdf`).
- [ ] **Expanded Error-Correction Modeling:** Support configurable `5×` and `7×` redundancy levels and insertion/deletion (`indel`) frame-shift mutation recovery.
- [ ] **Printable Lab Reports & History Drawer:** Export complete experiment summaries as PDF diagnostic reports and reload past sequences via a slide-out `localStorage` history drawer.

---

## 🎓 Academic Context

* **Author:** Aniket Singh (`USN: 25BTRIS009`)
* **Program:** B.Tech in Computer Science and Engineering (Cyber Security)
* **Institution:** School of Computer Science and Engineering, Faculty of Engineering and Technology, **JAIN (Deemed-to-be University)**, Bengaluru, India
* **Course:** *Biology for Engineers — Unit I: Biomolecules as Engineering Materials* (`CLO 1` & `CLO 6`)

---

## 📚 References

1. G. M. Church, Y. Gao, and S. Kosuri, *"Next-Generation Digital Information Storage in DNA,"* Science, vol. 337, no. 6102, p. 1628, 2012.
2. N. Goldman et al., *"Towards practical, high-capacity, low-maintenance information storage in synthesized DNA,"* Nature, vol. 494, pp. 77–80, 2013.
3. Y. Erlich and D. Zielinski, *"DNA Fountain enables a robust and efficient storage architecture,"* Science, vol. 355, no. 6328, pp. 950–954, 2017.
4. L. Organick et al., *"Random access in large-scale DNA data storage,"* Nature Biotechnology, vol. 36, pp. 242–248, 2018.
````[cite: 1, 2]
