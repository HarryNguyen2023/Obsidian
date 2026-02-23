## I. Overview
![[Pasted image 20260118145459.png]]
- The initial standardization of **Elliptic Curve Cryptography** ([[ECC]]) is defined in the [[RFC6090]], and there has been significant progress related to both efficiency and security of curves and implementations.
	- Notable examples are algorithms protected against certain [[Side-channel Attack]]
	- Various special prime shapes that allow faster modular arithmetic and a larger set of curve models from which to choose.
## II. Elliptic curves
- The [[RFC7748]] specifies 2 special elliptic curves that lend themselves to constant-time implementation and an exception-free scalar multiplication that is resistant to a wide range of [[Side-channel Attack]], including **timing and caching attacks**.
- They are both [[Montgomery Ladder]] curves (`v^2 = u^3 + Au^2 + u`) and thus have birationally equivalent **Edward** versions.
	- **Edward** curves support the fastest (currently known) complete formulas for the elliptic curves `x^2 + y^2 = 1 + d*x^2*y^2` for the primes `p=3 mod 4` and the twisted **Edward** curve `-x^2 + y^2 = 1 + d*x^2*y^2` when `p=1 mod 4`.
### 1. Curve 25519
- For the 128-bit security level, the prime `p = 2^255 - 19` is recommended for performance on the wide range of architectures.
- This prime is congruent to `1 mod 4`.
![[Pasted image 20260118153223.png]]
![[Pasted image 20260118153241.png]]
### 2. Curve 448
- For the 224-bit security level, the prime `p = 2^448 - 2^224 - 1` is recommended for performance on the wide range of architectures.
- This prime is congruent to `3 mod 4`.
![[Pasted image 20260118153628.png]]
![[Pasted image 20260118153642.png]]
### 3. Implementation
- The `X22519` and `X448` functions performs scalar multiplication on the [[Montgomery Ladder]] form of the above curves, used when implementing the [[Diffie-Hellman]].
- The function take a scalar and a `u-coordinate` as inputs and produce a `u-coordinate` as the output.
	- Although the function works internally with integers, the inputs and outputs are considered as 32-byte strings for `X25519` and 56-byte string for `X448`
	- The `u-coordinate` are elements of the underlying field `GF(2^255-19)` or `GF(2^448- 2^224 - 1)` and are encoded as an array of bytes, `u`, in little-endian order such that `u[0] + 256*u[1] + 256^2*u[2] + ...+ 256^(n-1)*u[n-1]` is congruent to the value of modulo `p` and `u[n-1]` is minimal.
	- When receiving such an array, implementations of `X25519` (not `X448`) MUST mask the MSB in the final byte, in order to **preserve the compatibility with point formats that reverse the sign bit for use in other protocols and to increase resistance to implementation fingerprinting**.
- The below code implementation for those elliptic curves are in Python, although the Python code is not intended to be performant nor side-channel free, and **the bit parameters are set to be 255 for X25519 or 448 for X448**.
```python
def decodeLittleEndian(b, bits):
	return sum([b[i] << (8 * i) for i in range ((bits + 7) / 8)])
	
def decodeUCoordinate(u, bits):
	u_list = [ord(b) for b in u]
	# Ignore any unused bits
	if bits % 8:
		u_list[-1] &= (1 << (bits%8)) - 1
	return decodeLittleEndian(u_list, bits)
	
def encodeUCoordinate(u, bits)
	u = u % p
	return ''.join([chr((u >> 8 * i) & 0xff) for i in range ((bits + 7) / 8)])
```
- Scalar are assumed to be **randomly generated** bytes
	- For `X25519`, in order to decode 32 random bytes as an integer scalar, set the 3 LSB of the first byte and the MSB of the last byte to be 0, set the second MSB of the last byte to 1 and finally decode as little-endian.
		- Or the resulting integer is of the form `2^254 + 8*a (0 < a < 2^251 - 1)`
	- For `X448`, set the 2 LSB of the first byte to 0, and the MSB of the last byte to 1
		- Or the resulting integer is of the form `2^447 + 4*a (0 < a < 2^445 - 1)`
```python
def decodeScalar25519(k):
	k_list = [ord(b) for b in k]
	k_list[0] &= 248
	k_list[31] &= 127
	k_list[31] |= 64
	return decodeLittleEndian(k_list, 255)
	
def decodeScalar448(k):
	k_list = [ord(b) for b in k]
	k_list[0] &= 252
	k_list[55] |= 128
	return decodeLittleEndian(k_list, 448)
```
- The implementation of these 2 functions including
	- Decode `k` and `u` into little-endian order of bytes string
	- Perform calculation
```python
x_1 = u
x_2 = 1
z_2 = 0
x_3 = u
z_3 = 1
swap = 0

for t in range (bits - 1):
	k_t = (k >> t) & 1
	swap ^= k_t
	(x_2, x_3) = cswap(swap, x_2, x_3)
	(z_2, z_3) = cswap(swap, z_2, z_3)
	swap = k_t

	A = x_2 + z_2
	AA = A^2
	B = x_2 - z_2
	BB = B^2
	E = AA - BB
	C = x_3 + z_3
	D = x_3 - z_3
	DA = D * A
	CB = C * B
	x_3 = (DA + CB)^2
	z_3 = x_1 * (DA - CB)^2
	x_2 = AA * BB
	z_2 = E * (AA + a24 * E)
	
(x_2, x_3) = cswap(swap, x_2, x_3)
(z_2, z_3) = cswap(swap, z_2, z_3)
return x_2 * (z_2^(p - 2))
```
- The `cswap` function SHOULD be implemented in constant-time, for example
```python
def cswap (swap, x_2, x_3):
	dummy = (0 - swap) & (x_2 ^ x_3)
	x_2 = x_2 ^ dummy
	x_3 = x_3 ^ dummy
	return (x_2, x_3)
```
## III. Side-channel considerations
- `X25519` and `X448` are designed  so that fast and constant-time implementation are easier to produce.
- The procedure above ensures that the same sequence of field operations is performed for all values of secret key, thus eliminating of common source of side-channel leakage.
- However, this alone does not prevent al side-channels by itself, and it is important that the pattern of memory accesses and jumps not depend on the values of any of the bits of `k`
- It is also important that the arithmetic used not leak information about the integers modulo `p` , for example by having `b*c` be distinguishable from `c*c`.
	- On some architectures, even primitive machine instructions, such as single-word division can have variable timing based on their inputs.
## IV. Diffie-Hellman consideration
- The above 2 **elliptic curve algorithms** can be used in the **Elliptic Curve [[Diffie-Hellman]]** ([[ECDH]]) protocol
	- Alice generates 32 random bytes in `a[0] + ... a[31]` and transmit `K_a = X25519(a,9)` to Bob, where 9 is the `u-coordinate` of the base point and is encoded as a byte with value 9, follow by 31 zero bytes.
	- Bob similarly generate 32 random bytes in `b[0] to b[31]`, computes `K_b = X25519(b,9)` and transmits it to Alice.
	- Using their generated values and the received input, Alice computes `X25519(a,K_b)` and Bob computes `X25519(b,K_a)`
	- Both now share `K = X25519(a, X25519(b,9)) = X25519(b, X25519(a,9))` as their share secret key.
	- Both MAY check without leaking extra information about the value of `K`, whether `K` is all zero value and abort if so.
	- Them, Alice and Bob can use a key-derivation function that includes `K, K_a, K_b` to generate the secret symmetric key.