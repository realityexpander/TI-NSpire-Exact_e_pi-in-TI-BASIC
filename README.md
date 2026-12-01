# exacte — Exact pi and e Value Finder for TI-Nspire CX II NON-CAS

A native TI-BASIC function that reconstructs simple exact mathematical expressions from decimal approximations on the TI-Nspire CX II NON-CAS and CAS graphing calculators.

Designed for Precalculus, Calculus I, trigonometry, and engineering students who want to check hand-calculated exact answers without a CAS calculator.

## Features

- Reduced integers and rational fractions.
- Simplified square roots and radical fractions.
- Integer and half-integer powers of Euler's number, including radical coefficients.
- Rational multiples of π (added in v6).
- Continued-fraction reconstruction, numerical verification, and candidate simplification.
- Native TI-Nspire mathematical constants in output strings, which can be evaluated with `expr()`.
- One public function, `exacte(x)`, callable from Calculator and Notes pages.
- No CAS, Python, Lua, or Ndless required.

## Examples

| Function call | Expected result |
| --- | --- |
| `exacte(0.25)` | `1/4` |
| `exacte(1.625)` | `13/8` |
| `exacte(-0.58620689655172)` | `-17/29` |
| `exacte(0.0007)` | `7/10000` |
| `exacte(1.4142135623731)` | `sqrt(2)` |
| `exacte(-1.60356745147455)` | `-3*sqrt(14)/7` |
| `exacte(2.4261226388505)` | `4/sqrt(e)` |
| `exacte(-14.7151776468577)` | `-40/e` |
| `exacte(0.89252064059372)` | `4/e^(3/2)` |
| `exacte(-5.97444820414367)` | `-120/e^3` |
| `exacte(3.14159265358979)` | `π` |
| `exacte(1.832595715)` | `7*π/12` |
| `exacte(4.9367884556411)` | `11*π/7` |
| `exacte(22/7)` | `22/7` |

Results are returned as strings, not symbolic CAS objects. The `e` shown above represents the native TI Euler constant, not an ordinary variable named `e`.

## Installation on TI-Nspire CX II NON-CAS

### Option 1 — Install an existing `.tns` library

If you already have a working `exacte.tns` library (or a verified release provides one):

1. Connect the calculator to your computer via USB and open TI-Nspire CX Student Software (or CAS Student Software).
2. Use the software's Content Explorer / connected handheld file browser to transfer `exacte.tns` into the calculator's **MyLib** folder.
3. On the calculator, open **doc → Refresh Libraries**.
4. Open a Calculator or Notes page and use the Catalog's library tab to select `exacte`, or enter the qualified name directly:

   ```text
   exacte\exacte(2.4261226388505)
   ```

   Expected result: `4/sqrt(e)`.

The first `exacte` is the library filename (without `.tns`); the second is the function name. If the library file has a different name, adjust the first part accordingly.

### Option 2 — Build the library from TI-BASIC text files

Recommended for the current source release. The earlier automatically generated `.tns` was experimental and had Program Editor code errors.

1. Create a new document in TI-Nspire Student Software.
2. In **Problem 1**, open **Program Editor → New**. Select **Function**, enter the function name, and select its library access level as listed below.
3. Enter the arguments and paste the function body from the corresponding text file. If the editor already generated `Define`, `Func`, and `EndFunc`, paste only the lines between `Func` and `EndFunc`; do not duplicate the wrapper.
4. Select **Check Syntax & Store → Check Syntax & Store** for each function. Create all functions in the same Problem 1, in dependency order:

   | Order | Function | Library access | Source version |
   | ---: | --- | --- | --- |
   | 1 | `contfrac(v,maxdenom)` | LibPriv | v5 |
   | 2 | `squarefactor(n)` | LibPriv | v3 |
   | 3 | `radicalform(v)` | LibPriv | v3 |
   | 4 | `eulerstring(j)` | LibPriv | v5 |
   | 5 | `formatresult(a,b,c,j)` | LibPriv | v5 |
   | 6 | `piformat(a,c)` | LibPriv | v6 |
   | 7 | `findmatches(x)` | LibPriv | v6 |
   | 8 | `allmatches(x)` | LibPriv | v3 |
   | 9 | `exacte(x)` | LibPub | v3 |

   When assembling from the original versioned text packages, use the newest source version indicated for each function. Do not use the old `lim` parameter; it is a reserved TI-Nspire keyword.

5. Verify that `eulerstring(j)` contains the native Euler-number character inside its string literal. If necessary, replace the copied glyph with TI's Euler constant using `@e` in Student Software or the handheld's symbol palette. Use the native `π` symbol in `piformat` and `findmatches` as well.
6. Add a **Notes** page in Problem 1 and test the functions as described below.
7. Save the finished document as `exacte.tns`, transfer it to **MyLib**, and refresh libraries as described in Option 1.

Only `exacte(x)` uses `LibPub` and appears in the library Catalog. The other functions use `LibPriv`; this hides them from the Catalog but does not prevent explicit calls by name.

### Updating a working v5 installation to v6

1. Create and store `piformat(a,c)` using `exacte_v6_piformat.txt` (`LibPriv`).
2. Replace and store `findmatches(x)` using `exacte_v6_findmatches.txt`.
3. Add the cases from `exacte_v6_NOTES_PI_TESTS.txt` to the existing Notes page. Update the old π `NO MATCH` test to expect `π`.
4. Save the document and refresh libraries. The other seven functions are unchanged.

## Testing in Notes

Insert a Math Box using the Notes application's **Insert Math Box** command. Enter one test call per box and place the expected result as normal Notes text alongside it.

Inside the library document's Problem 1, use the short name `exacte(x)`. In a different document, use `exacte\exacte(x)` or insert the function from the Catalog.

Example checks within Problem 1:

```text
exacte(0.25)                          → 1/4
exacte(2.4261226388505)               → 4/sqrt(e)
exacte(3.14159265358979)              → π
exacte(1.832595715)                   → 7*π/12
```

Check the native Euler constant and the numerical reconstruction:

```text
approx(expr(eulerstring(2)))
abs(expr(exacte(2.4261226388505))-2.4261226388505)<10^(-10)
abs(expr(exacte(7*π/12))-7*π/12)<10^(-10)
```

Expected: approximately `2.71828182845905`, `true`, and `true`, respectively. Enter just the expressions, not the arrows or expected answers, in the Math Boxes. For the full suite, use the original Notes tests together with the v6 π tests.

## How it works

The main search targets expressions of the form `(a*sqrt(b)/c)*e^(j/2)` and `a*π/c`. It uses continued fractions to recover rational coefficients, removes square factors to simplify radicals, and tests candidate expressions against the original input. Exact-looking rational matches are prioritized; π multiples are then checked before the radical/Euler search. Equivalent radical/Euler candidates are deduplicated and ranked by simplicity.

For π recognition, the function divides the input by π and reconstructs a fraction. If the strict search and the existing radical/Euler search find no match, it also checks rounded π multiples with small denominators.

## Limits and development status

- Coefficient magnitude up to 200, denominator up to 10,000, and radicand up to 10,000; the radical search also has internal bounds, so not every expression in this range is recoverable.
- Euler exponents from −4 to +4 in half-integer steps.
- π support covers rational multiples only, not π powers or mixed π/Euler/radical expressions.
- The main tolerance is approximately `3e-12` relative to the input. The rounded π fallback uses an absolute tolerance of `5e-10` and denominators up to 120.
- Returns `NO MATCH` when no supported candidate is found, or `AMBIGUOUS` when similarly ranked radical/Euler candidates cannot be distinguished by the scoring rule.
- A finite decimal cannot uniquely establish its original exact expression. Always verify answers independently and follow your instructor's calculator-use policy.
- v5 passed the user's calculator Notes tests. v6 π recognition passed Python-mirror regression tests; calculator-side v6 validation remains pending in the available project record.

## References

- [TI-Nspire Program Editor — Defining a Program or Function](https://education.ti.com/html/eguides/nspire/eg_nspire/en/content/eg_progeditor/m_progeditor/pr_defining_a_program_or_function.HTML)
- [TI-Nspire — Using Library Objects](https://education.ti.com/html/eguides/nspire/EG_Nspire/EN/content/m_libraries/lb_using_library_objects.HTML)
- [TI Pre-calculus Tools — exact_pi and PIRATIO](https://github.com/realityexpander/TI-Pre-calculus-Tools-TI-84_CE_EVO_TI-NSpire_CX_II)
- [Nishad Phadke — Pi and e (TI-89)](https://prosit.ticalc.org/archives/files/fileinfo/439/43932.html) — related conceptual work, not a direct port.

---

An independent TI-BASIC project; not affiliated with Texas Instruments.
