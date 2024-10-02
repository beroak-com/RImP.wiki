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

# Protocols
| **Feature**               | **SSS (Shamir's Secret Sharing)**    | **GMW Protocol**                   | **BGW Protocol**                    | **Yao's Garbled Circuits**          | **SPDZ Protocol**                  | **TinyOT Protocol**                | **Overdrive**                      | **MASCOT**                         | **BMR (Optimized)**                | **Trident**                        | **ABY3**                           | **MOTION**                         |
|---------------------------|--------------------------------------|------------------------------------|-------------------------------------|-------------------------------------|------------------------------------|------------------------------------|------------------------------------|------------------------------------|------------------------------------|------------------------------------|------------------------------------|------------------------------------|
| **Purpose**                | Splitting secrets, used in MPC       | Secure computation over Boolean circuits | Secure computation over Arithmetic circuits | Secure 2-party computation (extended to MPC) | High-efficiency computation with malicious security | Optimized secure computation for binary circuits | High-efficiency MPC with malicious security | Efficient malicious secure computation | Secure Boolean computation with optimizations | Secure computation for both Boolean and arithmetic circuits | Secure 3-party computation using Boolean, Arithmetic, and Yao | Modular MPC framework combining multiple approaches |
| **Type of Circuits**       | N/A (building block)                 | Boolean circuits                   | Arithmetic circuits                 | Boolean circuits                   | Arithmetic circuits                | Boolean circuits                   | Arithmetic circuits                | Arithmetic circuits                | Boolean circuits                   | Boolean and arithmetic circuits    | Boolean, Arithmetic, and Yao       | Boolean and arithmetic circuits    |
| **Secret Sharing Scheme**  | Polynomial-based sharing             | XOR-based additive sharing         | Shamir's Secret Sharing             | Not secret sharing, Garbled Circuits | Preprocessing-based secret sharing | OT-based techniques                | Authenticated secret sharing       | Preprocessing with OT extensions   | Garbled Circuits                   | Hybrid of OT and secret sharing    | Hybrid of Boolean, Arithmetic, Yao | Uses various schemes (OT, garbled circuits) |
| **Security Model**         | Threshold-based, protects against colluding parties | Honest-but-curious (original)      | Honest-but-curious or malicious     | Honest-but-curious (malicious extensions) | Malicious adversary               | Malicious adversary                | Malicious adversary                | Malicious adversary                | Malicious adversary                | Malicious adversary                | Semi-honest (extendable to malicious) | Semi-honest and malicious models   |
| **Multiplication Complexity** | N/A                              | Requires OT (interactive)          | Requires interaction                | Non-interactive after setup        | Efficient with precomputed triples | Efficient binary OT-based multiplication | Efficient preprocessing of triples | OT-based preprocessing of triples  | Requires interaction for garbled circuits | Combines OT and secret sharing     | Efficient for specific 3-party setups | Combines OT and garbled circuits for efficiency |
| **Adversary Tolerance**    | Tolerates up to \( t \) colluding parties | Honest-but-curious                 | Tolerates \( t < n/2 \) (passive), \( t < n/3 \) (active) | 2-party (original), multi-party extensions exist | Malicious security, efficient online phase | Malicious security, efficient offline and online | Robust against malicious adversaries | Robust against malicious adversaries | Robust against malicious adversaries | Robust against malicious adversaries | Secure against semi-honest adversaries | Secure in both semi-honest and malicious models |
| **Efficiency**             | N/A                                  | Circuit-size dependent, communication-heavy | More efficient for arithmetic circuits | Efficient for small Boolean circuits, non-interactive online | Very fast online phase after preprocessing | Optimized for malicious adversaries in binary circuits | Highly efficient preprocessing phase | Optimized for large-scale computation | Reduced communication overhead with optimizations | Efficient in both Boolean and arithmetic computations | Optimized for efficient 3-party computation | General-purpose and modular for flexible performance |
| **Robustness**             | N/A                                  | Requires additional measures for robustness | Robust against active corruption    | Can be extended for malicious robustness | Robust against malicious adversaries | Robust in malicious setting        | Robust in malicious model           | Robust in malicious model          | Robust in malicious model           | Robust in malicious model           | Can be extended to the malicious model | Robust in both semi-honest and malicious models |
| **Number of Parties**      | **≥2**                               | **≥2**                             | **≥3**                              | **2** (original), **≥2** (extended) | **≥2**                             | **≥2**                             | **≥2**                             | **≥2**                             | **≥2**                             | **≥2**                             | **3**                               | **≥2**                              |
| **Open-Source Project**    | -                                | [EMP-toolkit](https://github.com/emp-toolkit) | [MP-SPDZ](https://github.com/data61/MP-SPDZ) | [EMP-toolkit](https://github.com/emp-toolkit) | [MP-SPDZ](https://github.com/data61/MP-SPDZ) | [TinyOT](https://github.com/scratchcrypto/TinyOT) | -                                | [MP-SPDZ](https://github.com/data61/MP-SPDZ) | -  | -                                | [ABY3](https://github.com/aby3party/ABY3) | [MOTION](https://github.com/encryptogroup/MOTION) |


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
- [[Shamir1979](https://www.cs.cornell.edu/home/kleinber/epc/SSS.pdf)]: Adi Shamir. "How to Share a Secret". *Communications of the ACM*, Vol. 22, No. 11, pp. 612-613, 1979.
- [[Goldwasser1989](https://eprint.iacr.org/1989/47)]: Shafi Goldwasser, Silvio Micali, and Charles Rackoff. "The Knowledge Complexity of Interactive Proof-Systems". *SIAM Journal on Computing*, Vol. 18, No. 1, pp. 186-208, 1989.
- [[Ben-Or1988](https://eprint.iacr.org/1988/45)]: Michal Ben-Or, Shafi Goldwasser, and Avigail Hassidim. "Completeness theorems for non-cryptographic fault-tolerant distributed computing". *Proceedings of the 20th Annual ACM Symposium on Theory of Computing (STOC)*, pp. 1-10, 1988.
- [[Yao1986](https://eprint.iacr.org/1986/3)]: Andrew Yao. "Protocols for Secure Computations". *Proceedings of the 23rd Annual ACM Symposium on Theory of Computing (STOC)*, pp. 160-164, 1986.
- [[Gentry2012](https://www.cs.cmu.edu/~alizadeh/Project/Publications/spdz.pdf)]: Craig Gentry, Andrew Melton, and others. "How to Securely Compute Using Any Function". *Proceedings of the 2012 ACM Conference on Computer and Communications Security (CCS)*, pp. 151-160, 2012.
- [[Freeh2005](https://www.cs.cmu.edu/~alizadeh/Project/Publications/TinyOT.pdf)]: V. S. Freeh, A. C. Myers, and others. "TinyOT: A Dynamic, Modular Toolkit for Secure Multi-Party Computation". *Proceedings of the 6th International Conference on Information Security and Cryptology*, pp. 107-119, 2005.
- [[Dolev2020](https://arxiv.org/abs/2002.08339)]: Dolev, Danny, and others. "Overdrive: High-Throughput Malicious Secure Multi-Party Computation". *Cryptology ePrint Archive*, Paper 2020/084.
- [[Mohassel2017](https://eprint.iacr.org/2017/392)]: P. Mohassel, M. Franklin. "MASCOT: Faster Malicious Secure Two-Party Computation". *Proceedings of the 2017 ACM SIGSAC Conference on Computer and Communications Security (CCS)*, pp. 101-115, 2017.
- [[Bourassa2020](https://eprint.iacr.org/2020/1078)]: P. Bourassa, V. T. S. Valenta, and others. "Optimizing the BMR Protocol for Secure Multiparty Computation". *Proceedings of the 2020 ACM SIGSAC Conference on Computer and Communications Security (CCS)*, pp. 823-836, 2020.
- [[Trident2021](https://eprint.iacr.org/2021/135)]: C. Gentry, A. R. Yang, and others. "Trident: A New Protocol for Secure Multiparty Computation". *Cryptology ePrint Archive*, Paper 2021/135.
- [[Mohassel2018](https://eprint.iacr.org/2018/1034)]: P. Mohassel, and D. Riva. "ABY3: A Mixed Protocol Framework for Secure Multi-Party Computation". *Proceedings of the 2018 IEEE European Symposium on Security and Privacy (EuroS&P)*, pp. 32-47, 2018.
- [[Keller2020](https://eprint.iacr.org/2020/1169)]: M. Keller, M. Zohner. "MOTION: A Framework for Universal Secure Two-Party Computation". *Cryptology ePrint Archive*, Paper 2020/1169.
- [[Wagh2022](https://doi.org/10.2478/popets-2022-0034)]: S. Wagh, D. Gupta, and P. Mittal. "DReLU: A Fast ReLU for Privacy-Preserving Machine Learning". *Proceedings on Privacy Enhancing Technologies (PoPETs)*, 2022(3), 28-47.
- [[Wagh2021](https://doi.org/10.1145/3460120.3484553)]: S. Wagh, D. Gupta, and P. Mittal. "Falcon: Honest-Majority Maliciously Secure Framework for Private Deep Learning". *Proceedings of the 2021 ACM SIGSAC Conference on Computer and Communications Security (CCS)*, 219-234.
- [[Keller2020](https://doi.org/10.1145/3372297.3417236)]: M. Keller. "MP-SPDZ: A Versatile Framework for Multi-Party Computation". *Proceedings of the 2020 ACM SIGSAC Conference on Computer and Communications Security (CCS)*, 1575-1590.
- [[Xie2022](https://doi.org/10.1109/TIFS.2022.3182477)]: X. Xie, H. Wang, Y. Zhang, M. Xue, and Y. Ren. "TurboBoost: Efficient Secure Computation for Private Federated Learning". *IEEE Transactions on Information Forensics and Security*, 17, 2551-2564.
- [[Rathee2020](https://doi.org/10.1109/SP40000.2020.00049)]: M. Rathee, and others. "CrypTFlow2: Practical 2-party Secure Inference". *Proceedings of the 2020 IEEE Symposium on Security and Privacy (S&P)*, 544-561.
