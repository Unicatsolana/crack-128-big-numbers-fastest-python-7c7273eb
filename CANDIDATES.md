# Candidates measured

- Grouped CRT Pollard-Brent (kept): composites grouped to ~186-bit
  modulus, one rho sequence factors the whole group. Group sizes
  124/155/217/248/279 bits and batch gcd sizes 32/64/128/256 were
  swept in-process; 186 bits with batch 64 had the lowest total.
- Primorial gcd (kept, primes up to 30000): one batch gcd strips all
  small factors. Limits 1000/10000/100000 measured; 100000 gained
  little on hard mixes and cost parse/mod time on prime and smooth
  inputs, 1000/10000 left too much to rho.
- Rho inner loop (kept): unrolled 16 steps, batch product reduced
  modulo the group modulus every 4 steps. On fixed hard semiprimes
  this ran 200762 rho steps in 60.7 ms vs 69.7 ms for a plain loop
  with per-step reduction and 86.7 ms for unreduced batch products.
- Baillie-PSW primality (rejected): MR base 2 plus strong Lucas,
  verified against 12-base Miller-Rabin on all n < 200000, 3000
  random 62-bit numbers, and known pseudoprimes. It timed 11.8 ms
  per 128 large primes vs about 14 ms for the tiered 7-base
  Miller-Rabin, too small a gain for the extra edge cases.
- Fermat scan, 32 steps (kept): catches close-factor semiprimes and
  squares before rho; cost is 32 isqrt calls per large composite.
