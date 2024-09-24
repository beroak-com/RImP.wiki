# Vision

Our vision is to implement a Rust MPC compiler plugin, extend the language with complementary facilities using Rust macros, and to provide extensions to high level languages such as Python and Julia.

Rust offers a powerful macro system and extensibility features for code generation and domain-specific languages (DSLs). Rust's flexibility can be harnessed for MPC tasks. Here's how:

- DSLs: Rust macros can create custom DSLs, simplifying the syntax for writing MPC protocols. This abstraction hides the complexity of
  cryptographic operations, enhancing code readability and maintainability.

- Code generation: Rust procedural macros can generate code at compile-time based on annotations or metadata. This capability automates the creation of necessary code for setting up and executing MPC protocols, reducing manual effort and potential errors. Additionally, it would allow us to validate the correctness of the MPC implementation of the generated code by comparing its test outputs to the original one.

- Encryption and cryptographic primitives: Rust provides libraries with cryptographic primitives like encryption, secure hashing, and digital signatures. These can be used within macros to implement cryptographic operations required for MPC protocols.

# Architecture

## Macro, HIR or MIR?

***ACTION POINT:*** Validate with a PoC 

Ideally, we aim to exclusively use Rust's macro/compiler extension systems to implement these protocols. However, if needed, we still have the option of implementing secure transformations at the LLVM level.

```mermaid
flowchart TD

classDef blue fill:#ececff,stroke:#9370db
classDef yellow fill:#ffffde,stroke:#dada94


LIR["Low Level Intermediary
    Representation - LIR"]
LLVM_codde[LLVM Code]
Machine_code[Machine Code]

LIR -->|"Optimization"| LLVM_codde
LLVM_codde -->|"Assembler and linker"| Machine_code
M1 -->|"Borrow checking
        optimization"| LIR
M2 -->|"Borrow checking
        optimization"| LIR
M3:::blue -->|"Borrow checking
        optimization"| LIR

subgraph "RImP in Macro System" 
    subgraph R1["Rust source"]
        Case1["RImP MPC
        Rust macro system"]:::yellow
    end
    R1:::blue -->|"Parsing and desugaring"| H1["High Level Intermediary
                                             Representation - HIR"]
    H1 -->|"Type checking"| M1["Mid Level Intermediary
                                Representation - MIR"]
    
end

subgraph "RImP in Rust Compiler plugin HIR" 
    R2[Rust Source]-->|"Parsing and desugaring"| H2
    subgraph H2["HIR"]
            Case2["RImP MPC
                    Rust macro system"]:::yellow
    end
    H2:::blue -->|"Type checking"| M2["Mid Level Intermediary
                                    Representation - MIR"]
end

subgraph "RImP in Rust Compiler plugin MIR"
    R3[Rust Source]-->|"Parsing and desugaring"| H3["High Level Intermediary
                                             Representation - HIR"]
    H3 -->|"Type checking"| M3
    subgraph M3["MIR"]
        Case3["RImP MPC
            Rust macro system"]:::yellow
    end

end
```

## TEE integration