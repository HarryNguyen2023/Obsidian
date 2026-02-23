## I. Overview
- The [[Side-channel Attack]] is a type of security exploit that does not break the mathematical strength of the cryptographic algorithms such as [[AES]], [[RSA]], ...
- Instead, it exploits the **unintended information leakage** from the **physical implementation** of the crypto on real hardware.
- In other words, the algorithm is correct and secure in theory, but the way it runs on a CPU, smart card or MCU, phone, ... leaks side information through physical effects that correlate with secret data (especially the key).
- The attacker might measures these `side-channels` before statistically analyzes them to recover the secret private key.
## II. Types of side-channel attack

| **Type**            | **What the attacker measure**                                                 | **How it leaks secret**                                                                       | **Example**                                                                                       | **Target**                          |
| ------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **Timing attack**   | Execution time of machine operation                                           | Branches, lookups, loops, or early-exit conditions depend on secret bits => different runtime | Kocher's 1996 timing attack on [[RSA]]                                                            | Software libs, webservers, browsers |
| **Power attack**    | Power consumption                                                             | Different operations consume measurably different power                                       | **Simple Power Analysis** ([[SPA]]) and **Differential Power Analysis** ([[DPA]]) on smart cards. | Smart cards, embedded crypto, ...   |
| **Electromagnetic** | EM radiation/radio waves emitted by the chip                                  | Same as power, switching transistors create EM patterns correlated with data                  | Modern probe attacks on phones                                                                    | Phones, IoT contactless cards       |
| **Cache attack**    | Cache hits, misses, access patterns                                           | Secret-dependent memory accesses cause timing differences via shared cache                    | Prime + Probe, Flush + Reload, Spectre & Meltdown variants                                        | Clouds VMs, browsers, shared CPUs   |
| **Acoustic**        | Sound (coil whine, fan, keyboard clicks, capacitors)                          | Different computations produce slightly different sounds                                      | Acoustic key recovery from GnuPG RSA decryption                                                   | Laptops, phones                     |
| **Fault injection** | Intentionally induce errors (glitch, laser, voltage) and observe faulty ouput | Different fault analysis ([[DFA]]) compares correct vs faulty ciphertexts                     | Laser fault on [[AES]], rowhammer-style faults                                                    | Smart cards, secure elements        |
## III. Operations
- **Target operation**: usually something involving the secret key
	- Modular exponentiation ([[RSA]], classic [[Diffie-Hellman]])
	- Scalar multiplication `k x G` ([[ECDH]], [[ECDSA]])
	- [[AES]] rounds / table lookups
- **Collect traces**: run the target many times (hundred to millions) while measuring the side channel properties, e.g. power, timing, ...
- **Model the leakage**: assume the device leaks something like Hamming's weight of intermediate value, or whether a conditional jump has taken.
- **Statistical analysis**
	- **Simple Power Analysis** ([[SPA]]): look at single trace to see bigger patterns (e.g. square-and-multiply has very distinct power shapes)
	- **Differential Power Analysis** ([[DPA]]) | **Correlation Power Analysis** ([[CPA]]): use thousands of traces + known plaintexts to compute correlation between hypothesized key byte and measure leakage.
	- Template attacks/ machine learning: train on a similar device, then attack the target.
- **Recovery key bits**: iteratively guess and verify (often byte-to-byte or bit-by-bit)
## IV. Vulnerable targets
- The [[ECC]] is very regular in good implementations, but still leaks if not carefully protected
	- Conditional point addition vs doubling can create different power/EM signature
	- [[Montgomery Ladder]] or fixed-window methods can still leak via address-bit dependencies or memory access patterns.
	- Many real implementation on embedded devices (smart cards, secure elements) have been broken via [[DPA]], template attack on scalar multiplication.
- Modern safe cure like [[X25519]] were explicitly designed with side-channel resistance in mind (constant-time, no secret-dependencies branches, unified formula), which is one reason they are preferred over many NIST curves in new protocols.
## V. Good practice
- **Constant-time code**: no secret-dependencies branches, no variable-time operations (e.g. use `cmov` instead of `if`)
- **Blinding/randomization**: randomize intermediate values (projective blinding, exponent blinding)
- **Masking** (higher order): split secrets into shares so no single variable leaks much
- **Unified formula**: same formula for addition and doubling ([[Montgomery Ladder]], Edward curves)
- **Noise addition**: dummy operations to mask real ones.
- **Shielding/Filtering**: for power/EM (expensive, mostly used in military products)