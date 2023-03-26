# Overview
A complete refactor of the CPU package implementation to support community instructions, better code management and new features.
The `CPU` class will now read commands using an `InstructionResolver` instance.

# Goals
- Enable support for community CPU instructions.
- Improve code management across the CPU package.
- Clean up the codebase.
- Ease new feature support in the future.

## Non-goals
- Support new CPU architectures.
- Implement new instructions.
- Refactor the memory structure.