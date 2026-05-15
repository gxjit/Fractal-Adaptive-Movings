// ### Fractal Adaptive Movings (FAM)
// By Gurjit Singh

// A layered system of up to 6 adaptive moving averages, designed to reveal trend structure and bias with dynamic responsiveness. Instead of fixed smoothing, each MA adapts its alpha to market conditions using one of four methods:

// * ACMO: Adaptive CMO (momentum)
// * ARSI: Adaptive RSI (relative strength)
// * VOLA: Volume Adaptive (volume pressure)
// * FRMA: Fractal Roughness (fractal roughness, simplified FRAMA)

// MAs are plotted in gradated colors based on bullish or bearish alignment, making trend phases and transitions visually intuitive. Built-in crossover alerts signal potential shifts in bias.

// ### ⚙️ Inputs & Options

// * Source: Price input (default: close).
// * Moving (Type): ACMO, ARSI, VOLA, FRMA.
// * MA Lengths: Define up to 6 adaptive windows (MA 1–6).
// * Number of Movings: Choose 3–6 layers.
// * Use Wilder’s: Toggles Wilder vs EMA-style smoothing.
// * Colors & Contrast: Bullish/Bearish tones with adjustable depth transparency.
// * Offset: Shift plots forward/backward for visual alignment.

// ### 🔑 How to Use

// 1. Identify Trend Bias
//    * Fastest MA above slowest MA → Bullish bias 🐂
//    * Fastest MA below slowest MA → Bearish bias 🐻
//    * Transparency gradients reveal depth: compression signals indecision, while expansion marks directional strength.

// 2. Crossover Signals
//    * MA 1 crosses above the MA Last → Bullish alert 🐂
//    * MA 1 crosses below the MA Last → Bearish alert 🐻

// 3. Adaptive Edge
//    * ACMO / ARSI → best for momentum-driven markets.
//    * VOLA → Captures participation spikes, shifts tied to volume surges/drops.
//    * FRMA → excels in choppy, fractal-dominated conditions.

// 4. Layered Structure
//    * Use 3–4 MAs for clean directional structure.
//    * Use 5–6 MAs for finer-grained adaptive ribbon structure.

// ### 💡 Tips

// * Wilder’s smoothing is gentler than EMA, reducing whipsaws in sideways phases.
// * Contrast control enhances readability, especially when multiple MAs are stacked.
// * In ranges, focus on MA compression/expansion instead of crossovers.
// * Experiment with different adaptation methods depending on whether you want sensitivity to momentum, strength, volume, or fractals.  

// 👉 In short: Fractal Adaptive Movings gives you a layered, fractal-adaptive lens on market structure. Instead of static lines, each layer bends with momentum, strength, volume, or roughness—revealing when fractal patterns flow or fracture.

