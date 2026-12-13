Over the last few weeks I built ML-DSA, the new NIST post-quantum signature (FIPS 204), on a small FPGA board.

Earlier in my career I worked on RSA, ECDSA, AES and DES hardware for secure chips such as SIM cards: verification and clock frequency optimization. So I wanted to see what the post-quantum generation looks like in hardware. It is quite different: no big-number arithmetic, but polynomials with 23-bit coefficients, an NTT, and a lot of hashing with SHAKE, which is built on Keccak, the SHA-3 permutation standardized in 2015.

Without big-number multipliers, and with a small CPU running the control flow, the whole design fits on an entry-level board. Mine is an Arty A7 with an Artix-7 35T: a PicoRV32 RISC-V core runs the algorithm in C, and my own RTL accelerators do the heavy parts: SHAKE/Keccak, the NTT and polynomial arithmetic, and rejection sampling. The complete SoC uses about 11,600 LUTs, 56% of the device. A document goes in over UART, is stored in DDR3, and the board returns a 2420-byte signature.

How I checked it:
• each block verified with cocotb and Verilator against a Python model
• 30 of 30 NIST ACVP signature verification vectors pass on the board
• KeyGen and Sign match the NIST vectors in simulation
• OpenSSL 3.5 accepts the board's signature, and its own deterministic signature with the same key is identical to the board's, byte for byte

At 100 MHz, verification takes about 15 ms. Signing takes 25 to 135 ms, depending on how many times the algorithm has to retry.

The most useful lesson came from profiling: before I moved rejection sampling into hardware, expanding the public matrix took 42% of the verification time. One small RTL block cut verification from 3.2 to 1.8 million cycles.

NIST plans to retire RSA and ECDSA by 2035, so this kind of signing will move into network cards, HSMs and secure boot. Building it end to end was the best way I know to see where the hardware cost really is.

Code, testbenches and board logs: https://lnkd.in/eTRuxTW2
