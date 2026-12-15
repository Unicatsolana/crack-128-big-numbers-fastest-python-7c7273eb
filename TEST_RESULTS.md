# Test results

Python 3.13, `python3 -P -s main.py`, wall time including interpreter
start (do-nothing program: 0.018 s). Cap per test: 0.75 s. Every case
below also verified factor product, sorted order, and primality of
each factor with an independent 12-base Miller-Rabin.

Kit examples, exact match against reference output:

| case | n | time |
|---|---|---|
| ex1-brief | 3 | 0.023 s |
| ex2-edges | 15 | 0.066 s |
| p1-practice | 89 | 0.061 s |
| p2-full | 128 | 0.064 s |

Own cases:

| case | n | time |
|---|---|---|
| 5 semiprimes, both factors near 2^31 | 5 | 0.127 s |
| 1 semiprime near 2^31 x 2^31 | 1 | 0.027 s |
| primes near 2^62 (incl. 2^61-1, 2^62-57) | 12 | 0.023 s |
| prime powers (999999937^2, 2^61, 3^39, p^2 q) | 7 | 0.024 s |
| strong pseudoprimes + Carmichael numbers | 13 | 0.022 s |
| 128 primes near 2^62 | 128 | 0.040 s |
| 128 uniform in [2, 2^62) | 128 | 0.114 s |
| 128 mixed (5 hard + 11 medium + primes/uniform/small) | 128 | 0.487 s |

The mixed case is heavier than the hidden sizing in RULES.txt (at most
about 5 numbers with both factors above 2^28 and about 11 above 2^24
per test, sized so the reference finishes in 0.12-0.22 s). Against a
plain reference implementation (trial division below 1000, 7-base
Miller-Rabin, single-number Pollard-Brent, gcd every 128 steps) on
identical inputs, this entry was faster on 9 of 12 workloads: p2-full
0.066 vs 0.075 s, 128 uniform 0.109 vs 0.146 s, 128 products of 3-4
primes of 2^12-2^20 0.135 vs 0.203 s, 128 small-prime (log-uniform
10^3-10^9) times large prime 0.352 vs 0.440 s. It was slightly slower
on 5 hard semiprimes (0.093 vs 0.089 s), 11 medium products (0.077 vs
0.070 s), and 128 large primes (0.040 vs 0.038 s).
