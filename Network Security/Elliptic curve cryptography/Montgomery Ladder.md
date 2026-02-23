## I. Overview
- The [[Montgomery Ladder]] is one of the most widely used algorithms for scalar multiplication on elliptic curves (computing `k x P`, where `k` is a large scalar - usually the private key, and `P` is the bas point of the curve).
- It was introduced by `Peter L.Montgomery` in 1987 originally for speeding up the elliptic curve method of factorization, but then became extremely important in [[ECC]], especially on **Montgomery-form curves** like the [[X25519]] or [[X448]].
## II. Core idea
- Instead of the classic `double-and-add` method, which has variable number of additions depending on the bits of `k`, the [[Montgomery Ladder]]
	- Always performs exactly one point doubling + one point addition per bit of the scalar `k`.
	- Maintain 2 points `R0` and `R1` throughout the computation such that their difference is always the input point `P(R1-R0=P)`
	- Processes the scalar bits from MSB to LSB (left-to-right).
	- Uses only `x-coordinate` (in projective or differential coordinate) for most of the computation => avoids expensive field inversions until the very end.
```
Input:  Scalar k = (k_{m-1} ... k_1 k_0)_2   (binary, MSB first)
        Point P on the curve
Output: Q = k × P

Initialize:
  R₀ ← P              (difference point)
  R₁ ← 2P             (starting doubled point)

For each bit k_i from MSB-1 down to LSB (k_0):
  If k_i == 0:
    R₁ ← R₀ + R₁      (add)
    R₀ ← 2 × R₀       (double)
  Else:
    R₀ ← R₀ + R₁      (add)
    R₁ ← 2 × R₁       (double)

  // In both cases the invariant R₁ - R₀ = P is preserved
Return R₀   (or R₁ depending on final bit — usually adjusted)
```
- Actually, in real implementations we never do a real comparison like `if k[i] == 0` since the branching can be determined by a [[Side-channel Attack]]
	- Instead, we would use the **conditional swap** (described in the [[ECC]]): that swap the `R0` and `R1` depending on the secret bit `k[i]`
	- Always perform the same operation: double the point, add the other point, then conditionally swap.
	- This makes the execution path identical regardless of the secret bit is 0 or 1, leading to a better [[Side-channel Attack]] resistance.
## III. Pros and cons

| **Property**                  | **Benefit in practice**                                                         | **Important for**                                |
| ----------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------ |
| Regular constant time         | Same sequence of field operator regardless of the secret bits                   | Resistance to timing attacks, SPA                |
| Only x-coordinate need        | Fewer field multiplications + no inversion until final y-recovery               | Speed (especially on Montgomery curves)          |
| Differential addition formula | Very efficient unified doubling + differential add formulas                     | Curves `X25519`, `X448`                          |
| Twist security                | Protect against invalid curve/small-subgroup attack when points are unvalidated | Real world protocols such as [[Signal]], [[TLS]] |
- The time complexity of `double-and-add` is `~log2(k)doublings + ~0.5log2(k)adds`
- The time complexity of the [[Montgomery Ladder]]: exactly `log2(k)doublings + log2(k)adds`