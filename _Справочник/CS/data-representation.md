> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Представление данных]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Data Representation — CS Core

> [!important]
> Everything in a computer is just bits — on/off switches. How those switches become numbers, *negative* numbers, decimals, and text explains a whole family of "wait, what?" bugs. Starting with the most famous one on Earth: `0.1 + 0.2` gives `0.30000000000000004`.

> **Related:** [[computer-architecture]] | [[how-code-runs]] | [[_Справочник/backend/javascript|JavaScript]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Bits, bytes, binary, hex]] | 🟢 Easy |
| 2 | [[#Two's complement — how negatives work]] | 🔴 High |
| 3 | [[#Integer overflow]] | 🟡 Medium |
| 4 | [[#Floating point — why 0.1 + 0.2 isn't 0.3]] | 🔴 High |
| 5 | [[#Text — ASCII, Unicode, UTF-8]] | 🔴 High |
| 6 | [[#Endianness]] | 🟢 Easy |

---

## Bits, bytes, binary, hex
🟢 Easy

- **Bit** — one switch: 0 or 1.
- **Byte** — 8 switches together → 256 possible values (0–255).
- **Binary** is counting with only 0 and 1. **Hex** (base-16: `0-9`, `a-f`) is just a shorthand for it — one hex digit = exactly 4 bits, so a byte is two hex digits (`0xFF` = 255).

A few powers of 2 are worth having in your back pocket: 2⁸ = 256, 2¹⁰ ≈ 1,000 (a "K"), 2¹⁶ = 65,536 (max port number), 2³² ≈ 4.3 billion (IPv4 addresses).

---

## Two's complement — how negatives work
🔴 High

How do you store `-5` with only 0s and 1s? Almost every computer uses a clever scheme called **two's complement**.

- The leftmost bit is the sign: 0 = positive, 1 = negative.
- To make a number negative: **flip every bit, then add 1.**
- `5` = `00000101` → flip → `11111010` → +1 → `11111011` = `-5`.

Why this weird recipe won out over "just use a sign bit": with two's complement, **regular addition just works**. `5 + (-5)` overflows cleanly to `0`, no special cases, so the CPU needs only one adder for both. (Bonus: there's only one zero, not a separate `+0` and `-0`.)

---

## Integer overflow
🟡 Medium

Fixed-size integers **wrap around** like a car odometer rolling over. Add 1 to the maximum and you land on the *minimum*.

- Real fallout: the **Year 2038 problem** (32-bit timestamps overflow), and PSY's "Gangnam Style" once overflowing YouTube's 32-bit view counter (they moved to 64-bit).
- Most languages wrap **silently** (C, Java, Go) — which is how it becomes a security bug. JavaScript sidesteps it (all numbers are floats) but loses precision past `Number.MAX_SAFE_INTEGER` — reach for `BigInt` beyond that.

---

## Floating point — why 0.1 + 0.2 isn't 0.3
🔴 High

The most-asked "gotcha" in programming:

```js
0.1 + 0.2 === 0.30000000000000004   // true 😅
```

This is **not a bug**. Here's the honest one-sentence reason:

> Just like `1/3` can't be written exactly in decimal (`0.3333…` forever), **`0.1` can't be written exactly in binary** — it repeats forever. So the computer stores the *closest it can*, and two tiny rounding errors add up to something you can see.

Computers store decimals as `± mantissa × 2^exponent` (the **IEEE 754** format) — like scientific notation, but binary, with limited digits. Great range, but finite precision (~15–17 decimal digits).

> [!tip]
> The rules that fall out of this:
> - **Don't compare floats with `===`.** Check `Math.abs(a - b) < 1e-9` instead.
> - **Never store money as a float.** Use integer cents, or a decimal library. `$0.10 + $0.20` must be exact.
> - Weird values exist: `Infinity`, `-Infinity`, and `NaN` (which, famously, is not even equal to itself).

---

## Text — ASCII, Unicode, UTF-8
🔴 High

Where every "�" and garbled-text bug is born.

- **ASCII** — the original. 128 characters (`A` = 65, `a` = 97). Perfect for English, useless for the rest of the planet.
- **Unicode** — one giant numbered list of *every* character and emoji (`😀` = code point `U+1F600`). But it only assigns numbers — it doesn't say how to store them as bytes.
- **UTF-8** — the winning way to store those numbers. It's clever: **1 byte for plain ASCII** (so old English text is already valid UTF-8), up to 4 bytes for everything else.

> [!tip]
> The distinction interviewers dig for: **Unicode is the list of characters (the numbers); UTF-8 is one way to encode those numbers into bytes.** Fun gotcha: `"😀".length === 2` in JS, because `.length` counts UTF-16 chunks and the emoji needs two. Loop with `[...str]` to count real characters.

---

## Endianness
🟢 Easy

For a multi-byte number, which byte goes first? Two camps:
- **Big-endian** — biggest byte first, the way we write numbers. Used on the network.
- **Little-endian** — smallest byte first. Used by your x86/ARM CPU.

So `0x12345678` is stored `12 34 56 78` one way and `78 56 34 12` the other. You only ever notice when raw bytes cross between systems (files, network) — which is why network code explicitly converts byte order.

> [!tip]
> The name is a *Gulliver's Travels* joke about which end of a boiled egg to crack. The takeaway: inside one machine you'll never care; the second bytes cross a boundary, byte order turns into a real bug.

---

## Sources & further reading
- [The Floating-Point Guide — built from scratch for beginners](https://floating-point-gui.de/basic/)
- [Why 0.1 + 0.2 Doesn't Equal 0.3 — Built In (friendly walkthrough)](https://builtin.com/articles/0-1-0-2)
- [0.30000000000000004.com — the joke, made into a website](https://0.30000000000000004.com/)
- [The Absolute Minimum About Unicode — Joel Spolsky (a classic, and actually fun)](https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/)
