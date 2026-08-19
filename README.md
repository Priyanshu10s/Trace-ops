# TraceOps — Kernel-Level eBPF Telemetry & Distributed Observability

A high-performance, developer-first landing page and telemetry preview built for **TraceOps** — a real-time eBPF-powered API telemetry and observability platform.

---

## 🏗️ Architectural & Design Decisions

### 1. Why this approach over the obvious alternative?
Instead of building a generic, asset-heavy SaaS page with generic 3D illustrations and fabricated customer quotes, we designed an **engineer-centric, high-density observability dashboard preview**. This establishes instant product credibility within the first 3 seconds while maintaining sub-second First Contentful Paint (FCP) and zero runtime payload weight.

### 2. Trade-offs made under time limit
* **Current Implementation:** Utilized Tailwind CSS via CDN and vanilla DOM methods to eliminate build tooling overhead and ensure instant, zero-dependency multi-device deployment.
* **With Full Production Scope:** Would implement a full WebSocket stream emulator with interactive trace flame-graphs, an eBPF filter rule builder, and a toggleable light/dark mode design token system.

### 3. AI Usage & Personal Verification
* **AI Assistance:** Leveraged AI to scaffold the core Tailwind layout tokens and structure realistic low-level Linux kernel telemetry terminology (eBPF ringbuffer metrics, `kprobe:sock_sendmsg`, `sk_buff` decoding).
* **Manual Verification:** Personally validated responsive viewport bounds down to 390px mobile constraints, tuned the dark-mode zinc contrast ratios for accessibility, verified clipboard API event listeners with UI state feedback, and tested interactive toast counters.

---

## ⚡ Key Features

- **Linear / Raycast / Vercel Aesthetic:** Dark Zinc-950 base palette (`#09090b`), ambient violet radial glow, and glowing emerald live status indicators.
- **Simulated Real-Time Kernel Dashboard:**
  - Dynamic UTC live clock running with sub-second accuracy.
  - 3 Core Metrics: P99 Ingress Latency (14.8ms), System Throughput (18.4k req/s), and Host CPU Overhead (0.31% vCPU).
  - Continuous simulated trace stream with pause/resume controls and dynamic method badges (GET, POST, PUT, DELETE).
- **Interactive CLI Installation Bar:** One-click copy for `curl -sSL traceops.dev/install | sh` with 2-second checkmark feedback.
- **Architectural & Benchmark Breakdown:** Direct kernel hook diagram vs. user-space proxy overhead and empirical latency/CPU benchmarks.
- **Interactive Early Access Modal:** Clean modal dialog with email validation and toast alerts.
- **Easter Egg:** Click the `v1.0.0-rc` version badge 5 consecutive times to unlock Kernel Mode toast notification.

---

## 🛠️ Tech Stack

- **HTML5** Semantic Structure
- **Tailwind CSS** (CDN) with custom zinc/violet/emerald color tokens & animations
- **Lucide Icons**
- **Vanilla JavaScript** (Zero heavy external frameworks)
- **Typography:** `Inter` (UI) and `JetBrains Mono` (Kernel Metrics & Logs)

---

## 🚀 Running Locally

You can serve the landing page with any static file server:

```bash
# Python
python -m http.server 3000

# Node.js
npx serve .
```

Open [http://localhost:3000/index.html](http://localhost:3000/index.html) in your browser.
