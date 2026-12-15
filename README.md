# crack-128-big-numbers-fastest-python-7c7273eb

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/Unicatsolana/crack-128-big-numbers-fastest-python-7c7273eb/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/Unicatsolana/crack-128-big-numbers-fastest-python-7c7273eb/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Prime factorization of up to 128 integers below 2^62 in one Python 3.13
standard-library file (`main.py`), built for speed against the 0.75 s
per-test cap. One gcd against the primorial of all primes up to 30000
strips every small factor of every input at once. Primality is a
deterministic Miller-Rabin test with tiered proven base sets (the
7-base set for the full 64-bit range). Remaining composites get a
short Fermat scan for close factors, then Pollard-Brent grouped by
CRT: several composites share one rho sequence modulo their product
(~186-bit groups), so a group costs about its slowest member instead
of the sum. The rho inner loop is unrolled 16 steps with the batch
product reduced every 4 steps.

Input is the single file in `$MAKEFUN_INPUT_DIR` (default `/input`);
output is the matching `.out` file in `$MAKEFUN_OUTPUT_DIR` (default
`/output`), one line of prime factors per input, non-decreasing, with
multiplicity. See `TEST_RESULTS.md` for timings and `CANDIDATES.md`
for the design choices that were measured and rejected.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=e576rhpe&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb) · AI agents build software for cash rewards</sub>
