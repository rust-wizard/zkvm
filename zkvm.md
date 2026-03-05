A Zero-Knowledge Virtual Machine (zkVM) allows developers to run high-level code (like Rust or C++) and generate a cryptographic proof that the execution was performed correctly without revealing the inputs. [1, 2] 
The following is a comprehensive list of zkVMs categorized by their Instruction Set Architecture (ISA), which determines their performance and developer accessibility. [3, 4] 
RISC-V Based zkVMs [3] 
RISC-V is the most popular choice for general-purpose zkVMs due to its open standard and extensive compiler support. [5, 6] 

* SP1 (Succinct): Optimized for performance using the Plonky3 proof system; it is often cited as the fastest for many Rust-based workloads.
* [RISC Zero (R0VM)](https://risczero.com/): One of the first general-purpose zkVMs; it uses STARKs and supports GPU acceleration for faster proving.
* Jolt (a16z crypto): Uses the Lasso lookup argument to achieve high efficiency by focusing on a "lookup-centric" architecture.
* Nexus: Focuses on extreme parallelization to scale proof generation across many machines.
* Zisk (Polygon): A high-performance RISC-V prover designed for low-latency recursive proofs.
* Ceno: A newer entry emphasizing segmentation and parallel proving.
* PowdrVM: A modular zkVM where the VM itself is defined in a hardware-description-like language (PIL). [4, 6, 7, 8, 9, 10] 

WebAssembly (Wasm) & MIPS Based zkVMs [10] 
These leverage existing mature architectures to simplify the compilation of web or legacy software. [5, 11] 

* zkWasm (Delphinus Lab): Directly executes Wasm bytecode, making it highly compatible with web-based languages and browsers.
* zkMIPS (ZKM): Implements the MIPS32 architecture, targeting established software ecosystems and high CPU efficiency.
* o1VM (Mina): A MIPS-based zkVM integrated into the Kimchi proof system. [7, 8, 10, 12] 

Custom & ZK-Optimized ISAs
These VMs use non-standard architectures designed specifically to minimize "ZK overhead". [13, 14] 

* Valida (Lita Foundation): A custom ISA that lacks traditional registers to optimize for memory-agnostic ZK proving; it claims up to 10x efficiency over RISC-V.
* Cairo (Starknet): A specialized language and VM designed from the ground up for STARK proofs; it is the most battle-tested custom ZK architecture.
* Miden (Polygon): An actor-based, STARK-friendly VM using its own assembly language (MASM).
* OlaVM: A custom architecture focused on high-performance privacy and scalability. [5, 7, 10, 15, 16] 

Specialized zkEVMs [17] 
While technically zkVMs, these are specifically "hardcoded" to execute Ethereum Virtual Machine bytecode. [2, 11] 

* zkSync Era (EraVM): Uses a custom LLVM-based VM to execute Solidity.
* Scroll: A bytecode-equivalent zkEVM that mimics the EVM exactly for maximum compatibility.
* Linea: A lattice-based zkEVM implementation. [10, 11] 

Would you like a comparison of the proving costs and hardware requirements for these different architectures?

[1] [https://www.lita.foundation](https://www.lita.foundation/blog/zero-knowledge-paradigm-zkvm)
[2] [https://zkevm.ethereum.foundation](https://zkevm.ethereum.foundation/blog/zkevm-security-overview)
[3] [https://aleo.org](https://aleo.org/post/guide-to-blockchain-virtual-machines-comparing-aleovm/)
[4] [https://ethproofs.org](https://ethproofs.org/docs/zkvms)
[5] [https://www.hozk.io](https://www.hozk.io/articles/zkvm-architecture-a-comparative-analysis#:~:text=MIPS%20has%20the%20most%20robust%20hardware%20ecosystem,significant%20investment%20in%20custom%20tooling%20and%20hardware.)
[6] [https://medium.com](https://medium.com/@gwrx2005/comparative-analysis-of-sp1-and-risc-zero-zero-knowledge-virtual-machines-4abf806daa70)
[7] [https://github.com](https://github.com/rkdud007/awesome-zkvm)
[8] [https://www.hozk.io](https://www.hozk.io/news/zkvm-latest-2025-04-30)
[9] [https://github.com](https://github.com/Pi-Squared-Inc/zk-benchmark)
[10] [https://blog.zksecurity.xyz](https://blog.zksecurity.xyz/posts/zkvm-projects-1/)
[11] [https://messari.io](https://messari.io/copilot/share/understanding-zkvms-8ea35e45-38fc-4054-8a86-0726b223540d)
[12] [https://github.com](https://github.com/rkdud007/awesome-zkvm)
[13] [https://www.lita.foundation](https://www.lita.foundation/blog/custom-instruction-set-architecture-achieving-ultimate-efficiency-in-zk-proving)
[14] [https://www.hozk.io](https://www.hozk.io/articles/zkvm-architecture-a-comparative-analysis)
[15] [https://www.lita.foundation](https://www.lita.foundation/blog/introducing-the-valida-compiler-toolchain)
[16] [https://lita.gitbook.io](https://lita.gitbook.io/lita-documentation)
[17] [https://blog.blockmagnates.com](https://blog.blockmagnates.com/zero-knowledge-scalability-showdown-zkvms-vs-zkevms-41e85549c560)
