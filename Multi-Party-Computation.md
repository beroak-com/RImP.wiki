# Background
Multi Parti Computation (MPC) protocols facilitate interaction and computation among a group of parties, enabling them to jointly evaluate a function using their private inputs while maintaining strict privacy, revealing only the output. The potential applications of MPC are vast and diverse, ranging from privacy-preserving auctions, private DNA comparisons, and private machine learning to threshold cryptography and beyond [[Lindell2020](https://eprint.iacr.org/2020/300)]. As a result, MPC has garnered significant attention in academic research since its inception in the 1980s [[Yao1986](https://doi.org/10.1109/SFCS.1986.25), [Goldreich1987](https://doi.org/10.1145/28395.28420)]. In recent times, MPC has advanced to a point where it is efficient enough for practical use, transitioning from a purely theoretical concept to a technology actively employed in various industries [[Lindell2020](https://eprint.iacr.org/2020/300)].

Early MPC compilers, such as Fairplay [[BenDavid2008](https://doi.org/10.1145/1455770.1455804)] and Sharemind [[Bogdanov2008](https://eprint.iacr.org/2008/289)], have effectively demonstrated the feasibility of applying MPC to real-world applications. Consequently, numerous other implementations and compilers have emerged, each tailored to specific MPC protocols. Some noteworthy examples include PICCO [[Zhang2013](https://doi.org/10.1145/2508859.2516752)], Obliv-C [[Zahur2015](https://eprint.iacr.org/2015/1153)], TinyGarble [[Songhori2015](https://doi.ieeecomputersociety.org/10.1109/SP.2015.32)], Wysteria [[Rastogi2014](https://doi.org/10.1109/SP.2014.48)], Frigate [[Mood2016](https://doi.org/10.1109/EuroSP.2016.20)], SPDZ/SPDZ-2 [[Damgard2011](https://eprint.iacr.org/2011/535), [Damgard2012](https://eprint.iacr.org/2012/642), [Keller2013](https://eprint.iacr.org/2013/143)], and SCALE-MAMBA. Furthermore, there are newer implementations that are actively developed, such as MPC back-ends like MP-SPDZ [[Keller2020](https://eprint.iacr.org/2020/521)], ABY/HyCC/MOTION [[Braun2020](https://eprint.iacr.org/2020/1137)] and MPC-lib [[Canetti2020](https://eprint.iacr.org/2020/492.pdf)] frameworks. For a comprehensive overview of different MPC implementations, a valuable resource can be found in [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)] and [[AwesomeMPC](https://github.com/rdragos/awesome-mpc)]


# Implementations
Current MPC compiler frameworks follow the same modular approach, with specialized modules specializing on different tasks [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)]:

- **Front-end**: essentially a user-friendly, high-level language, aimed at facilitating the usage of MPC protocols;
- **Compiler**: that takes the high-level language script and converts it into an intermediary representation (often a circuit), understandable by the back-end;
- **Back-end**: the core engine, which executes an MPC protocol and produces an output.

The MPC compiler designer faces a challenge in finding the right balance between transparency and flexibility. MPC protocols perform differently than insecure computation, and hiding these differences completely from users can lead to code that is not suitable for secure computation. On the other hand, giving direct access to various back-end representations assumes users have advanced cryptographic knowledge, but allows them to optimize protocols. To achieve both expressiveness and efficiency without requiring deep cryptographic knowledge, automatically selecting the best MPC protocol for different code parts is necessary. However, current MPC compilers do not tackle this automatic optimization [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)].

## Architecture
|                 | Dev language | AES-NI<sup>1</sup> | Independent | Extension       | Library |
|-----------------|--------------|--------------------|-------------|-----------------|---------|
| EMP-toolkit     | C++          | &#11044;           | &#9711;      | &#9711;         | &#11044; |
| Obliv-C         | OCaml, C     | &#11044;           | &#9711;      | &#11044; (C)    | &#9711;  |
| ObliVM          | Java         | &#11044;           | &#11044;     | &#9711;         | &#9711;  |
| TinyGarble      | C/C++        | &#11044;           | &#9711;      | &#11044; (Verilog)| &#9711;  |
| Wysteria        | OCaml        | -                  | &#11044;     | &#9711;         | &#9711;  |
| ABY             | C++          | &#11044;           | &#9711;      | &#9711;         | &#11044; |
| SCALE-MAMBA     | Python, C++  | -                  | &#11044;     | &#9711;         | &#9711;  |
| Sharemind       | C/C++        | -                  | &#11044;     | &#9711;         | &#9711;  |
| PICCO           | C/C++        | -                  | &#9711;      | &#11044; (C)    | &#9711;  |
| Frigate         | C++          | -                  | &#11044;     | &#9711;         | &#9711;  |
| CBMC-GC         | C++          | -                  | &#9711;      | &#11044; (C)    | &#9711;  |
| MP-SPDZ         | Python, C++  | &#11044;           | &#11044;     | &#9711;         | &#9711;  |
| MPyC            | Python       | &#11044;           | &#9711;      | &#9711;         | &#11044; |
| mpc-lib         | c++          | -                  | &#9711;      | &#9711;         | &#11044; |

**Table 1:** Other implementations: Architecture [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)]

<sup>1</sup> AES Native Implementation (at architecture instruction level)

## Features
|                 | Protocol family  | Parties  | Mixed-mode  | Semi-Honest | Malicious | Dishonest Majority | Inf. Theoretical Security  | Threshold |
|-----------------|------------------|----------|-------------|--------------|-----------|--------------------|----------------------------|-----------|
| EMP-toolkit     | GC<sup>1</sup>   | 2        | &#11044;     | &#11044;       | &#11044;    | -                   | &#9711;                    | -         |
| Obliv-C         | GC<sup>1</sup>   | 2        | &#11044;     | &#11044;       | &#9711;    | -                   | &#9711;                    | -         |
| ObliVM          | GC<sup>1</sup>   | 2        | &#11044;     | &#11044;       | &#9711;    | -                   | &#9711;                    | -         |
| TinyGarble      | GC<sup>1</sup>   | 2        | &#9680;     | &#11044;       | &#9711;    | -                   | &#9711;                    | -         |
| Wysteria        | MC               | 2+       | &#11044;     | &#11044;       | &#9711;    | &#9711;             | &#9711;                    | &#9711;   |
| ABY             | GC<sup>1</sup>, MC  | 2     | &#11044;     | &#11044;       | &#9711;    | -                   | &#9711;                    | -         |
| SCALE-MAMBA     | Hybrid           | 2+       | &#11044;     | &#11044;       | &#11044;    | &#11044;             | &#9711;                    | &#11044; | 
| Sharemind       | Hybrid           | 3        | &#11044;     | &#11044;       | &#9711;    | &#9711;             | &#11044;                    | &#9711;   |
| PICCO           | Hybrid           | 3+       | &#11044;     | &#11044;       | &#9711;    | &#9711;             | &#9711;                    | &#11044;   |
| Frigate         | -                | 2+       | &#9680;     | -             | -          | -                   | -                          | -         |
| CBMC-GC         | -                | 2+       | &#9680;     | -             | -          | -                   | -                          | -         |
| MP-SPDZ         | GC<sup>1</sup>, MC, Hybrid  | 2+  | &#9680;     | &#11044;       | &#11044;    | &#11044;             | &#9680;                    | &#11044;   |
| MPyC            | MC               | 1+       | &#11044;     | &#11044;       | &#9711;    | &#9711;             | &#9680;                    | &#11044;   |

**Table 2:** Other implementations: Basic features [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)]

<sup>1</sup> Garbled Circuits

## Types and operations

|                | Boolean | Fixed int | Arbitrary int | Fix/Float | Array | Dynamic array | Struct |
|----------------|---------|-----------|---------------|-----------|-------|---------------|--------|
| **Our vision** | &#11044;| &#11044;  | &#11044;      | &#11044;  | &#11044;| &#11044;      | &#11044;|
| EMP-toolkit    | &#11044;| &#11044;  | &#11044;      | &#11044;  | &#11044;| &#11044;      | &#11044;|
| Obliv-C        | &#11044;| &#11044;  | &#9711;        | &#11044;  | &#11044;| &#11044;      | &#11044;|
| ObliVM         | &#9711; | &#11044;  | &#11044;      | &#11044;  | &#9680;| &#11044;      | &#9680;|
| Wysteria       | &#11044;| &#11044;  | &#9711;        | &#9711;    | &#9680;| -             | &#11044;|
| ABY            | &#9680; | &#11044;  | &#9711;        | &#9680;   | &#11044;| &#9711;        | &#11044;|
| SCALE-MAMBA    | &#9711; | &#11044;  | &#9680;        | &#11044;  | &#11044;|  &#9711;    | &#9680;|
| Sharemind      | &#11044;| &#11044;  | &#9711;        | &#11044;  | &#11044;| &#11044;      | &#11044;|
| PICCO          | &#9680; | &#11044;  | &#11044;      | &#9680;   | &#11044;| &#11044;      | &#11044;|
| Frigate        | &#9711; | &#11044;  | &#11044;      | &#9711;    | &#11044;| &#9711;        | &#11044;|
| CBMC-GC        | &#11044;| &#11044;  | &#9711;        | &#9680;   | &#11044;| &#9711;        | &#11044;|
| MP-SPDZ        | &#11044;| &#11044;  | &#11044;      | &#11044;  | &#11044;|  &#9711;    | &#11044;|
| ABY3           |         | &#11044;  | &#9711;?       | &#11044;  | &#11044;|               |        |
| MPyC           | &#11044;| &#11044;  | &#11044;      | &#11044;  | &#11044;|               |        |

**Table 3:** Other implementations: Data types [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)]

|                | Logical | Comparisons | Addition | Multiplication | Division | Bit-shift | Bitwise |
|----------------|---------|-------------|----------|----------------|----------|-----------|---------|
| **Our vision** | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| EMP-toolkit    | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| Obliv-C        | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| ObliVM         | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| Wysteria       | &#9711; | &#11044;    | &#11044;| &#11044;       | &#9680;| &#9711;    | &#9711;|
| ABY            | &#11044;| &#11044;    | &#11044;| &#11044;       | &#9711; | &#9711;    | &#9711;|
| SCALE-MAMBA    | &#9711; | &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| Sharemind      | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| PICCO          | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| Frigate        | &#9711; | &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| CBMC-GC        | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| MP-SPDZ        | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044;|
| MPyC           | &#11044;| &#11044;    | &#11044;| &#11044;       | &#11044;| &#11044;  | &#11044; |

**Table 4:** Other implementations: Operators [[Hastings2019](https://doi.org/10.1109/SP.2019.00028)]

# References
- [Lindell2020](https://eprint.iacr.org/2020/300): Yehuda Lindell. "Secure Multiparty Computation (MPC)". Cryptology ePrint Archive, Paper 2020/300.
- [Yao1986](https://doi.org/10.1109/SFCS.1986.25): Andrew Chi-Chih Yao. "How to generate and exchange secrets". In: 27th Annual Symposium on Foundations of Computer Science (sfcs 1986).
- [Goldreich1987](https://doi.org/10.1145/28395.28420): O. Goldreich, S. Micali, and A. Wigderson. "How to Play ANY Mental Game". In: Proceedings of the Nineteenth Annual ACM Symposium on Theory of Computing. STOC '87.
- [BenDavid2008](https://doi.org/10.1145/1455770.1455804): Assaf Ben-David, Noam Nisan, and Benny Pinkas. "FairplayMP: A System for Secure Multi-Party Computation". In: Proceedings of the 15th ACM Conference on Computer and Communications Security. CCS '08.
- [Bogdanov2008](https://eprint.iacr.org/2008/289): Dan Bogdanov, Sven Laur, and Jan Willemson. "Sharemind: a framework for fast privacy-preserving computations". Cryptology ePrint Archive, Paper 2008/289.
- [Zhang2013](https://doi.org/10.1145/2508859.2516752): Yihua Zhang, Aaron Steele, and Marina Blanton. "PICCO: A General-Purpose Compiler for Private Distributed Computation". In: Proceedings of the 2013 ACM SIGSAC Conference on Computer & Communications Security. CCS '13.
- [Zahur2015](https://eprint.iacr.org/2015/1153): Samee Zahur and David Evans. "Obliv-C: A Language for Extensible Data-Oblivious Computation". Cryptology ePrint Archive, Paper 2015/1153.
- [Songhori2015](https://doi.ieeecomputersociety.org/10.1109/SP.2015.32): E. M. Songhori, S. U. Hussain, A. Sadeghi, T. Schneider, and F. Koushanfar. "TinyGarble: Highly Compressed and Scalable Sequential Garbled Circuits". In: 2015 IEEE Symposium on Security and Privacy (SP).
- [Rastogi2014](https://doi.org/10.1109/SP.2014.48): Aseem Rastogi, Matthew A. Hammer, and Michael Hicks. "Wysteria: A Programming Language for Generic, Mixed-Mode Multiparty Computations". In: 2014 IEEE Symposium on Security and Privacy.
- [Mood2016](https://doi.org/10.1109/EuroSP.2016.20): Benjamin Mood, Debayan Gupta, Henry Carter, Kevin Butler, and Patrick Traynor. "Frigate: A Validated, Extensible, and Efficient Compiler and Interpreter for Secure Computation". In: 2016 IEEE European Symposium on Security and Privacy (EuroS&P).
- [Damgard2011](https://eprint.iacr.org/2011/535): I. Damgard, V. Pastro, N. P. Smart, and S. Zakarias. "Multiparty Computation from Somewhat Homomorphic Encryption". Cryptology ePrint Archive, Paper 2011/535.
- [Damgard2012](https://eprint.iacr.org/2012/642): Ivan Damgard, Marcel Keller, Enrique Larraia, Valerio Pastro, Peter Scholl, and Nigel P. Smart. "Practical Covertly Secure MPC for Dishonest Majority – or: Breaking the SPDZ Limits". Cryptology ePrint Archive, Paper 2012/642.
- [Keller2013](https://eprint.iacr.org/2013/143): Marcel Keller, Peter Scholl, and Nigel P. Smart. "An architecture for practical actively secure MPC with dishonest majority". Cryptology ePrint Archive, Paper 2013/143.
- [Keller2020](https://eprint.iacr.org/2020/521): Marcel Keller. "MP-SPDZ: A Versatile Framework for Multi-Party Computation". Cryptology ePrint Archive, Paper 2020/521.
- [Braun2020](https://eprint.iacr.org/2020/1137): Lennart Braun, Daniel Demmler, Thomas Schneider, and Oleksandr Tkachenko. "MOTION - A Framework for Mixed-Protocol Multi-Party Computation". Cryptology ePrint Archive, Paper 2020/1137.
- [Hastings2019](https://doi.org/10.1109/SP.2019.00028): Marcella Hastings, Brett Hemenway, Daniel Noble, and Steve Zdancewic. "SoK: General Purpose Compilers for Secure Multi-Party Computation". In: 2019 IEEE Symposium on Security and Privacy (SP).
- [[Canetti2020](https://eprint.iacr.org/2020/492.pdf)]: Ran Canetti and Nikolaos Makriyannis and Udi Peled. "UC Non-Interactive, Proactive, Threshold ECDSA". In: Cryptology {ePrint} Archive, Paper 2020/492.
- [[AwesomeMPC](https://github.com/rdragos/awesome-mpc)]: Up-to-date list of MPC frameworks.