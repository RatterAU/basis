<div align="center">

<img src="docs/hero.svg" alt="BASIS. What the position actually cost you. A cost-basis calculator for 0DTE options, showing the averaging-down curve bending toward the buy price without ever reaching it" width="100%">

<br>

### The cost-basis calculator for options

You are down on the position and the fill is right there. What does taking it actually do to your average, and what does it cost you to find out?

<br>

## Try it now

### <a href="https://ratterau.github.io/basis/">https://ratterau.github.io/basis/</a>

<a href="https://ratterau.github.io/basis/"><img src="https://img.shields.io/badge/▶%20%20OPEN%20BASIS-0B5FD0?style=for-the-badge&logoColor=white" alt="Open BASIS" height="42"></a>

<sub>Opens straight in the browser. No install, no signup, no account.</sub>

<br>

![One file](https://img.shields.io/badge/one_file-44_KB-0B1B33?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-1F7A4D?style=flat-square)
![No build](https://img.shields.io/badge/build_step-none-1F7A4D?style=flat-square)
![MIT](https://img.shields.io/badge/licence-MIT-555?style=flat-square)
![No tracking](https://img.shields.io/badge/analytics-none-1F7A4D?style=flat-square)

<br>

[The number](#the-number) · [What if I add](#what-if-i-add) · [Get me to](#get-me-to) · [Reading the position](#reading-the-position) · [Under the hood](#under-the-hood)

</div>

<br>

<div align="center">
  <img src="docs/light.png" width="900" alt="BASIS in light mode: three fills in the ledger, an average cost of $0.8933 across six contracts, the position panel with breakeven and open P/L, the what-if panel modelling four more contracts at $0.55, and the target solver">
  <br>
  <sub>Three fills, six contracts, one average. Everything to the right of it is what the next buy would do.</sub>
</div>

<br>

<table>
<tr>
<td width="62%" valign="top" align="center">
  <img src="docs/dark.png" width="100%" alt="The same position in dark mode">
  <br>
  <sub><b>Light and dark,</b> both built rather than inverted, following the system by default.</sub>
</td>
<td width="38%" valign="top" align="center">
  <img src="docs/mobile.png" width="62%" alt="BASIS on a phone, the two columns stacked and the ledger reflowed">
  <br>
  <sub><b>On a phone</b> the columns stack and the ledger drops its weight column. Down to 360px.</sub>
</td>
</tr>
</table>

<br>

## The number

Average cost is contract-weighted:

```
             Σ (price × contracts)
average  =  ───────────────────────
                Σ contracts
```

One contract at $1.50, then one at $1.00, averages **$1.25**. That much everyone can do in their head.

Ten at $1.00 and one at $2.00 does not average $1.50. It averages **$1.09**, because the second fill is one eleventh of the position and gets one eleventh of the vote. That is the arithmetic people actually get wrong, and it gets worse the more uneven the fills are — which, when you are averaging down into a move, is every time.

BASIS takes any number of fills at any size, weights them properly, and shows the cost in dollars rather than points: every figure is premium × multiplier, so `$0.8933` across six contracts reads as **$536 of real money**, not 5.36 of something.

## What if I add

The panel on the right models a buy without committing it. Type a price and a size and you get the new average, the new position size, the extra capital, and — the one that matters — **how the breakeven moves**.

```
  4 contracts at $0.55 pulls the average down $0.1373 to $0.756,
  for $220 more at risk. The new fills would be 40% of the position.
```

Underneath it is the curve, which is the part worth internalising.

**Averaging down has sharply diminishing returns.** The first contract you add does most of the work. The tenth barely moves the number, and the average asymptotes toward the price you are buying at without ever reaching it. You cannot average your way to a $0.55 basis by buying at $0.55; you can only get arbitrarily close, at arbitrarily large risk.

The curve draws that directly: average cost against contracts added, your proposed size marked on it, the buy price as a dashed floor it never touches. If the point you are aiming at sits out on the flat part of the curve, you are paying a lot of capital for very little basis.

Happy with it? **Commit as a fill** drops it into the ledger.

## Get me to

The inverse question, which is usually the real one. *I want my average at $0.80 and I can buy at $0.55 — how many?*

Solving `avg₀·q₀ + p·n = target·(q₀ + n)` for `n`:

```
          q₀ (avg₀ − target)
   n  =  ────────────────────
            target − p
```

BASIS gives the exact fractional answer, the whole number of contracts rounded **up** — so you land at or under the target rather than just short of it — the capital that takes, and what percentage of the position would then be new.

It also refuses honestly. Ask for an average below the price you are buying at and it says so, rather than returning a plausible-looking number, because no quantity of contracts at $0.55 gets an average under $0.55.

## Reading the position

| | |
|---|---|
| **Average cost** | The headline, to the precision that actually exists. Cents in full weight, the tail dimmed. |
| **Capital in** | Premium × contracts × multiplier. What left the account. |
| **Open P/L** | Against a mark you type in, in dollars and as a percentage of premium. |
| **To break even** | How far the *premium* has to move from the mark, not the underlying. |
| **Max loss** | Equal to capital in, and stated plainly, because on a long option it always is. |
| **Breakeven underlying** | Optional. Give it a strike and a side and it adds or subtracts the average: `strike + premium` for a call, `strike − premium` for a put. |
| **Averaged down from** | The distance travelled from the first fill to where the basis sits now. |
| **Double or zero** | The two ends of the day, in dollars. On 0DTE both are live outcomes. |

The multiplier is a field, not a constant. Leave it at 100 for US equity options, set it to 1 to average anything else — shares, crypto, a stack of the same thing bought at different prices. The maths does not care what the contract is.

## Running it yourself

```bash
git clone https://github.com/RatterAU/basis.git
cd basis
open index.html
```

That is the whole setup. No build, no dependencies, no `package.json`. Serve it with `python3 -m http.server 8000` if you would rather, or drop `index.html` on any static host.

Sanity-check the maths anytime: open the console and run `basisCheck()`. It asserts the worked examples, that weighting is by contracts and not by fill count, that the average always lands between the cheapest and dearest fill, that the solver round-trips exactly against the forward calculation over a few hundred random books, that rounding contracts up never overshoots the target, that adding below the average always lowers it and never past the buy price, and that unreachable targets return nothing instead of nonsense.

## Under the hood

| | |
|---|---|
| **Size** | one file, ~44 KB, zero dependencies |
| **Storage** | `localStorage`, on your machine. No account, no server, nothing leaves the page |
| **Input** | any number of fills, fractional sizes allowed, edited in place |
| **Keyboard** | <kbd>Enter</kbd> adds a fill, <kbd>⌫</kbd> on an empty row removes it, <kbd>↑</kbd><kbd>↓</kbd> move between rows |
| **Theme** | light and dark, system by default, remembered |
| **Mobile** | responsive to 360px |
| **Check** | `basisCheck()` in the console, assertions only |

## What this is not

No chains, no greeks, no P/L curve at expiry, no order entry, no broker connection. It does not know what you are holding and it does not fetch a price — the mark is a number you type, because the moment it starts polling a free feed it inherits every way that feed can be stale or wrong.

It is one calculation done properly, with the consequences of it made legible.

## Fine print

Little tool I built for myself. It is not financial advice, I am not liable for anything you do with it, and averaging down into a position that expires today is a decision with a clock on it — the calculator tells you what it costs, not whether to do it. Check your fills against your broker.

MIT licensed. Take it, fork it, do whatever.
