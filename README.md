# 2026 Wealth, FIRE & Prop-Trading Calculators

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![JavaScript](https://img.shields.io/badge/javascript-ES6-yellow.svg)
![Last Commit](https://img.shields.io/badge/last%20commit-2026--12--07-brightgreen.svg)
![Stars](https://img.shields.io/badge/stars-⭐%20star%20this%20repo-gold.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Three genuinely useful, open-source financial formulas — free forever, MIT licensed.** Compound growth, your FIRE number, and prop-firm position sizing, with copy-paste code in Python and JavaScript.

> 🚀 **Want the complete offline web apps?** The full Pro suite — interactive FIRE simulator, debt snowball vs. avalanche visualizer, cashflow gauge, net-worth snapshot, trader risk & edge journal with CSV export, and 100+ local-business scripts — is on Gumroad:
> **[👉 Upgrade to the Complete Offline Web Apps & Pro Suite on Gumroad](https://masfaz.gumroad.com/)**
> Use code **WEALTH25** for 25% off.

Try the free interactive version in your browser first — no signup, no download:
**[⚡ Free Lite Sandbox — Wealth & Risk Mini Calculator](https://masajioppa.github.io/2026-wealth-fire-and-prop-trading-calculators/)**

---

## What's inside

| File | What it does |
|---|---|
| `compound_growth.py` | Future value of monthly investing (the raise-invested math) |
| `fire_number.py` | Your FIRE number: 25× annual expenses, plus years-to-FIRE |
| `position_size.py` | Prop-firm position sizing + daily drawdown guardrail |
| `examples.py` | Worked examples for all three formulas |

No dependencies. Python 3.8+ or any modern browser for the JS versions. Everything runs locally — your numbers never leave your machine.

---

## Formula 1 — Compound Growth (Future Value of Monthly Investing)

A raise is not just extra pay. Invested monthly, it compounds. This is the formula behind "a $10,000 raise is worth $144,000 in 10 years."

**Formula:** FV = PMT × [((1 + r)^n − 1) / r], where r = annual return ÷ 12, n = years × 12.

```python
def future_value_monthly(pmt, annual_return_pct, years):
    """Future value of investing `pmt` every month.
    Example: $833/mo at 7% for 10 years -> ~$144,180."""
    r = annual_return_pct / 100 / 12
    n = years * 12
    if r == 0:
        return pmt * n
    return pmt * (((1 + r) ** n - 1) / r)

print(f"${future_value_monthly(833, 7, 10):,.0f}")   # $144,180
print(f"${future_value_monthly(1000, 7, 10):,.0f}")  # $173,085
```

```javascript
function futureValueMonthly(pmt, annualReturnPct, years) {
  const r = annualReturnPct / 100 / 12, n = years * 12;
  return r === 0 ? pmt * n : pmt * ((Math.pow(1 + r, n) - 1) / r);
}
console.log(futureValueMonthly(833, 7, 10).toFixed(0)); // 144180
```

**Worked example:** $10,000 raise → invest $833/month at 7% for 10 years → **$144,180** (only $99,960 of that is contributions — **$44,220 is pure growth**).

---

## Formula 2 — Your FIRE Number (the 25× Rule)

Financial Independence = the portfolio that funds your expenses at a 4% safe withdrawal rate. FIRE number = annual expenses × 25.

```python
def fire_number(monthly_expenses):
    """FIRE number from monthly expenses. $3,000/mo -> $900,000."""
    return monthly_expenses * 12 * 25

def years_to_fire(current_savings, monthly_investment, annual_return_pct,
                  monthly_expenses, max_years=60):
    """Simulate month by month until savings reach the FIRE number."""
    target = fire_number(monthly_expenses)
    balance, months, r = current_savings, 0, annual_return_pct / 100 / 12
    while balance < target and months < max_years * 12:
        balance = balance * (1 + r) + monthly_investment
        months += 1
    return months / 12, target

years, target = years_to_fire(50_000, 1_500, 7, 3_000)
print(f"FIRE number: ${target:,.0f} — {years:.1f} years to FIRE")
# FIRE number: $900,000 — ~19.1 years to FIRE
```

```javascript
function fireNumber(monthlyExpenses) { return monthlyExpenses * 12 * 25; }
// $3,000/mo expenses -> $900,000 FIRE number
```

**Worked example:** $3,000/month expenses → FIRE number **$900,000**. Starting from $50,000 and investing $1,500/month at 7%, you get there in **~19.1 years**.

---

## Formula 3 — Prop-Firm Position Size & Drawdown Guardrail

Size every trade from risk first. Never risk a fixed lot size — risk a fixed percentage, and let the stop distance set the size.

**Formulas:**
- Risk per trade ($) = account × risk%
- Forex lots = risk$ ÷ (stop pips × pip value per lot) — EURUSD/GBPUSD: $10/pip/lot; USDJPY: pip value = $1,000 ÷ price
- Gold lots = risk$ ÷ (price distance × $100) — XAUUSD, 100 oz per lot
- Daily drawdown budget ($) = account × max daily drawdown%
- Losses until limit = floor(daily budget ÷ risk per trade)
- Breakeven win rate = 1 ÷ (1 + R), where R = average reward:risk

```python
import math

def position_size_forex(account, risk_pct, stop_pips, pip_value=10.0):
    risk_usd = account * risk_pct / 100
    return risk_usd / (stop_pips * pip_value)

def position_size_gold(account, risk_pct, price_distance):
    risk_usd = account * risk_pct / 100
    return risk_usd / (price_distance * 100)

def losses_until_daily_limit(account, risk_pct, max_daily_dd_pct=5.0):
    risk_usd = account * risk_pct / 100
    budget = account * max_daily_dd_pct / 100
    return math.floor(budget / risk_usd)

def breakeven_win_rate(avg_r):
    return 1 / (1 + avg_r)

print(position_size_forex(100_000, 1, 50))        # 2.00 lots EURUSD, 50-pip stop
print(position_size_gold(100_000, 1, 8))          # 1.25 lots XAUUSD, $8 stop
print(losses_until_daily_limit(100_000, 1, 5))    # 5 losses before the 5% limit
print(f"{breakeven_win_rate(2):.1%}")             # 33.3% win rate breaks even at 2R
```

```javascript
function positionSizeForex(account, riskPct, stopPips, pipValue = 10) {
  return (account * riskPct / 100) / (stopPips * pipValue);
}
function lossesUntilLimit(account, riskPct, maxDailyDdPct = 5) {
  return Math.floor((account * maxDailyDdPct / 100) / (account * riskPct / 100));
}
```

**Worked example:** $100k account, 1% risk ($1,000), EURUSD 50-pip stop → **2.00 lots**. Daily limit 5% ($5,000) → **5 straight losses** and you're done for the day. At a 2R average winner, a **33.3% win rate breaks even** — most traders quit at 40% thinking they're losing when the math says they're profitable.

---

## Quick start

```bash
git clone https://github.com/YOUR-USERNAME/2026-wealth-fire-and-prop-trading-calculators.git
cd 2026-wealth-fire-and-prop-trading-calculators
python3 examples.py
```

Or copy any single function above into your own script — that's the point of MIT.

---

## Free vs. Pro — what the formulas don't give you

| | 🆓 Free (this repo) | 🚀 Complete Pro Suite on Gumroad |
|---|---|---|
| Compound growth formula | ✅ Code above | ✅ Interactive calculator + chart + scenarios |
| FIRE number formula | ✅ Code above | ✅ Full FIRE simulator, inflation-adjusted, years-to-FIRE |
| Position size formula | ✅ Code above | ✅ Live calculator for Forex, Gold, Indices, Crypto |
| Debt payoff | ❌ | ✅ Snowball vs. Avalanche visualizer + timeline |
| Cashflow & savings rate | ❌ | ✅ Gauge, breakdown bars, 30-year projections |
| Net-worth snapshot | ❌ | ✅ 1-click print / PDF report |
| Trade journal | ❌ | ✅ LocalStorage log, stats, CSV export |
| Expectancy matrix | ❌ | ✅ Win-rate × R-multiple matrix |
| Local-business scripts | ❌ | ✅ 150 ad scripts, automation blueprints, SEO playbook |
| Works offline | ✅ (code) | ✅ (single-file web apps) |
| Price | **Free (MIT)** | **$34.99–$67.00 · code WEALTH25 = 25% off** |

### 🚀 Upgrade to the Complete Offline Web Apps & Pro Suite on Gumroad

**[👉 Get the Complete Pro Suite on Gumroad — 25% off with WEALTH25](https://masfaz.gumroad.com/)**

The free formulas above are yours forever. The Pro suite is for people who want the answers without doing the math by hand — interactive apps, journals, and 100+ done-for-you scripts, all offline, all instant access.

---

## Contributing

PRs welcome — especially new worked examples, more instruments in the position-size calculator, and translations. Open an issue first for big changes.

## License

MIT License — free to use, copy, modify, and distribute, including commercially, with attribution. See `LICENSE` for the full text. (Note: the MIT license covers this open-source repo only. The Gumroad Pro suite is sold under its own commercial license and is not open source.)

## Disclaimer

Educational tools only — not financial advice. Trading and investing involve risk, including possible loss of principal. Past performance does not guarantee future results.
