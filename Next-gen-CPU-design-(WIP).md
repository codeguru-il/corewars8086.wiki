# Overview
A complete refactor of the CPU package implementation to support community instructions, better code management and new features.
The `CPU` class will now read commands using an `InstructionResolver` instance, and custom interrupts will be handled using a static instance of the same class (`IVT`).

# Goals
- Enable support for community CPU instructions.
- Improve code management across the CPU package.
- Clean up the codebase.
- Ease new feature support in the future.

## Non-goals
- Support new CPU architectures.
- Implement new instructions.
- Refactor the memory package structure.

# Existing situation
Currently, the main class handling all CPU operations in the engine is the `CPU` class in the `il.co.codeguru.corewars8086.cpu` package. All instructions are implemented directly in this class, essentially as a large switch statement. The `CpuState` class stores the register values for each CPU, and memory is handled using the `RealModeMemory` interface and its implementation (in the `il.co.codeguru.corewars8086.memory` package). Opcodes for the CPU are fetched using the `OpcodeFetcher` class. All custom interrupts (currently `0x86` and `0x87`) are implemented as part of the unified instruction handling logic in the `CPU` class.

# New solution
The CPU package will be split into multiple parts - each handling a different part of the instruction logic.

The `CPU` class will be replaced (first as an opt-in for testing purposes, and eventually completely) by the `NgCpu` class. This class will contain one public method - `void runNextInstruction()` which will utilize a refactored `NgOpcodeFetcher` class to read the opcode to execute. The instruction will then be resolved using an instance of the `InstructionResolver` class, which contains a `Hashtable` of instructions. Each instruction is stored as a lambda function of the `Instruction` interface (signature `void execute(NgCpuState, RealModeMemory, NgOpcodeFetcher, NgRegisterIndexingDecoder, NgIndirectAddressingDecoder) throws CpuException, MemoryException`).

The `InstructionResolver` class will contain a `resolve(byte opcode)` method that will accept an opcode value and return the associated `Instruction`. The various instructions will be stored statically in utility classes stored by category, and combined at runtime into a single resolver.