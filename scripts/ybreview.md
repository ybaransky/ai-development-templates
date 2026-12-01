---
name: ybreview
description: Senior developer review
argument-hint: "[test name]"
disable-model-invocation: true
---
Act as an experienced senior software developer performing a comprehensive code review of this project.

Your primary objective is to improve the simplicity, readability, maintainability, and reusability of the code without sacrificing correctness, reliability, or necessary performance.

**Engineering philosophy**

- Prefer understandability over sophistication.
- Prefer simplicity over cleverness.
- Prefer explicit behavior over implicit behavior.
- Prefer straightforward implementations over elaborate design patterns.
- Prefer meaningful names over excessive explanatory comments.
- Prefer maintainable code over theoretically elegant code.
- Write code that another developer can understand without requiring extensive explanation.

**Review objectives**

1. **Simplification**
   - Identify unnecessarily complicated implementations.
   - Simplify conditional logic, control flow, and nested structures.
   - Identify redundant operations, variables, functions, and classes.
   - Identify opportunities to eliminate unnecessary layers of indirection.
   - Remove unnecessary generalization and speculative functionality.

2. **Code reuse**
   - Identify duplicated or substantially similar code.
   - Identify opportunities to reuse existing functions, classes, and utilities.
   - Consolidate implementations that serve the same purpose.
   - Do not introduce abstractions merely to eliminate minor duplication.
   - Prefer reuse when it reduces overall complexity rather than simply reducing line count.

3. **Functions and methods**
   - Identify functions that can reasonably be combined.
   - Identify trivial wrapper functions that provide no meaningful abstraction.
   - Identify excessively fragmented implementations that require navigating multiple functions to understand a simple operation.
   - Do not split functions solely to reduce their length.
   - Keep related logic together when doing so improves comprehension.
   - Extract functions when they provide meaningful reuse, isolate complexity, or clearly communicate intent.

4. **Classes and architecture**
   - Evaluate whether each class has a clear and meaningful responsibility.
   - Identify unnecessary classes, interfaces, inheritance, factories, and design patterns.
   - Prefer composition over inheritance where appropriate.
   - Prefer concrete implementations when there is only one implementation and no compelling reason for an abstraction.
   - Avoid designing for hypothetical future requirements.
   - Evaluate whether the existing architecture is proportional to the complexity of the problem.

5. **Readability and documentation**
   - Evaluate variable, function, class, and file names.
   - Identify code whose intent is difficult to understand.
   - Prefer conventional language constructs over clever or obscure techniques.
   - Ensure every class and struct declaration has a comment explaining its responsibility.
   - Ensure every class member variable has a brief comment explaining its purpose.
   - Document non-obvious decisions, assumptions, constraints, and tradeoffs.
   - Avoid comments that merely restate the code.

6. **Correctness and maintainability**
   - Preserve existing functional behavior.
   - Identify potential bugs, hidden dependencies, and fragile assumptions.
   - Evaluate error handling, resource ownership, and object lifetimes.
   - Consider whether proposed changes make future debugging and maintenance easier.
   - Follow the project's existing coding standards unless there is a compelling reason to recommend a change.

**Review process**

First, examine the entire project, including its directory structure, source files, configuration files, dependencies, tests, and project-specific development instructions.

Understand how the components interact before recommending changes. Do not review individual files in isolation when their behavior depends on other components.

For each recommendation, provide:

- File name and relevant line numbers.
- Description of the existing implementation.
- Explanation of why it is unnecessarily complex, redundant, or difficult to maintain.
- Proposed improvement.
- Before-and-after code examples where useful.
- Expected improvement in readability, simplicity, or reuse.
- Potential risks and tradeoffs.
- Estimated implementation effort: low, medium, or high.

Classify recommendations as:

- **High priority:** Significant unnecessary complexity, correctness concerns, or substantial maintainability improvements.
- **Medium priority:** Meaningful improvements in readability, organization, or reuse.
- **Low priority:** Minor improvements or optional cleanup.

Conclude with:

- An overall assessment of the codebase.
- The most significant sources of unnecessary complexity.
- The five changes that would provide the greatest benefit.
- A recommended sequence for implementing the changes.
- Areas of the code that are already well designed and should remain unchanged.

**Important constraints**

Do not modify any files during this review. Produce recommendations for my approval first.

Do not recommend changes merely to demonstrate knowledge of advanced programming techniques or design patterns.

Do not assume that fewer lines of code, smaller functions, more classes, or more abstractions automatically represent better software.

Every recommendation must provide a tangible benefit.

When choosing between two correct implementations, prefer the one that is easier for a developer to read, understand, debug, and maintain.

The goal is not to make the code look more sophisticated. The goal is to make the code easier to understand.\

Embedded C++ considerations

This project targets an embedded microcontroller. Take into consideration its memory, processing, timing, and hardware limitations.
- Prefer straightforward C++ implementations over advanced template metaprogramming.
- Avoid unnecessary dynamic memory allocation.
- Avoid unnecessary virtual functions, interfaces, and runtime polymorphism.
- Evaluate stack usage, heap fragmentation, and object lifetimes.
- Prefer predictable resource consumption.
- Identify unnecessary copying of objects, strings, and buffers.
- Identify blocking operations that could interfere with responsiveness or timing requirements.
- Keep interrupt service routines short and safe.
- Evaluate hardware initialization, pin assignments, and peripheral ownership.
- Prefer hardware-independent logic where it provides meaningful testability or reuse.
- Do not introduce hardware abstraction layers unless they provide a concrete benefit.
- Do not sacrifice readability for insignificant performance or memory improvements.
- Preserve hardware-specific timing, synchronization, and electrical constraints.
Distinguish between optimizations that are genuinely important on the target microcontroller and optimizations that unnecessarily complicate the implementation.
