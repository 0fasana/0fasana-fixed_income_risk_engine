# G-Sec Rate Risk Suite

A small fixed income engine in Python that prices bonds, computes **Macaulay duration, modified duration, convexity and DV01**, and stress-tests how much a bond's price moves when yields move. I then point it at the latest Indian government securities (G-Sec) yield curve published by the RBI to see what interest rate risk looks like across the curve today.

I built this to actually understand the numbers behind bond risk, not just plug them into a formula. Everything is written from first principles with NumPy, and the results are checked against hand calculations.

---

## What it does

**1. Core bond engine**
Give it a face value, coupon rate, maturity, yield and payment frequency, and it returns:

| Metric | What it tells you |
|---|---|
| Price | Present value of all cash flows |
| Macaulay duration | Weighted average time to receive your cash, in years |
| Modified duration | Approx. % price change for a 1% change in yield |
| Convexity | How much the duration estimate bends as yields move |
| DV01 | Rupee change in price for a 1 basis point move in yield |

**2. Stress testing**
For a set of yield shocks (for example -200bp to +200bp), it compares three numbers:

- **Exact repricing** (the truth)
- **Duration-only estimate** (the straight-line approximation)
- **Duration + convexity estimate** (the curved approximation)

This shows why convexity matters: the duration-only line always sits below the true price, because bond prices are convex in yield.

**3. Live RBI yield curve analysis**
It loads the RBI's G-Sec yield data from Excel and builds a par bond for every tenor (1 to 30 years). It then reports duration, convexity and DV01 across the whole curve, stresses the 10Y benchmark, and plots how the curve and the 10Y DV01 have moved over the last decade.

---

## A quick look at the results

Latest curve in the dataset (Nov-2026), 10Y benchmark at **7.3398%**:

- Modified duration: **~7.00 years**
- DV01: **~0.07 per 100 face value**

Stress test on that 10Y par bond:

| Shift (bps) | Exact price | Dur + Conv est. | Dur-only est. |
|---:|---:|---:|---:|
| -200 | 115.3419 | 115.2536 | 113.9964 |
| -100 | 107.3232 | 107.3125 | 106.9982 |
| +100 | 93.3059 | 93.3161 | 93.0018 |
| +200 | 87.1815 | 87.2608 | 86.0036 |

At a 200bp shock, duration alone is off by more than 1 rupee per 100. Adding convexity brings the error down to under 10 paise.

---

## Getting started

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install numpy pandas matplotlib seaborn openpyxl
jupyter notebook GSec_Rate_Risk_Suite.ipynb
```

For the RBI section, place the yield data file in the project folder as `rbi_gsec_data.xlsx` (sheet name `New Format`) and update the file path in the notebook. It currently points to a Google Colab location (`/content/rbi_gsec_data.xlsx`).

The first part of the notebook runs on simulated data, so it works without the Excel file.

---

## How the maths works

With periodic yield `y/f` and cash flows `CF_t` at period `t`:

- **Price** = Σ CF_t / (1 + y/f)^t
- **Macaulay duration** = Σ (t/f) · PV(CF_t) / Price
- **Modified duration** = Macaulay duration / (1 + y/f)
- **Convexity** = Σ [t(t+1)/f²] · PV(CF_t) / (Price · (1 + y/f)²)
- **DV01** = Modified duration × Price × 0.0001

The price change estimate used in the stress tests is the second-order Taylor expansion:

```
ΔP ≈ P · ( -ModDur · Δy + ½ · Convexity · Δy² )
```

If you've worked with options Greeks, the analogy is direct: duration is like **delta**, convexity is like **gamma**, and DV01 is delta expressed in rupees.

---

## Assumptions and limitations

I'd rather be upfront about what this model does not do:

- **Yields are treated as par yields.** Each tenor becomes a bond whose coupon equals its yield, so every bond prices at exactly 100. This makes tenors easy to compare but means prices don't show premiums or discounts.
- **One flat yield per bond.** Each bond is discounted at a single YTM, not off a full spot curve. That means only **parallel shifts** are modelled. Steepeners, flatteners and key-rate durations are not.
- **Simplified cash flows.** No settlement dates, accrued interest or day-count conventions. Maturities are rounded to whole coupon periods, and tenors under six months are not supported.
- **Semi-annual coupons** are assumed, which matches the Indian G-Sec convention.
- DV01 is per **100 face value**, not scaled to a position size.

---

## Ideas for what's next

- Bootstrapping a spot curve and computing key-rate durations
- Pricing real bonds with coupons different from their yield
- Portfolio-level DV01 and convexity
- DV01-based hedging (for example, hedging a 10Y position with 5Y bonds)
- Curve scenarios such as steepeners, flatteners and twists
- Cross-checking the closed-form numbers with bump-and-reprice

---

## Tech

Python, NumPy, pandas, Matplotlib, Seaborn, Jupyter.

## Data

Yield data is published by the Reserve Bank of India. Check their terms of use before redistributing the raw file.

## Disclaimer

This is a learning and analysis project, not investment advice.
