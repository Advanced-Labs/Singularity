# Midori: Evolution of SIPs and Additional Concepts

> **Note**: Midori was Microsoft's successor to Singularity, developed from ~2008-2015. While Midori itself was never open-sourced, significant details have been shared through Joe Duffy's blog posts and other sources. This document captures Midori's extensions to Singularity's concepts that may be relevant to a Linux implementation.

## Midori Overview

Midori was a research/incubation project that explored innovations across Microsoft's entire software stack:
- Programming language (M#, a derivative of C#)
- Compilers
- Operating system
- Services and applications
- Programming models

The project had a heavy focus on **cloud computing, concurrency, and safety**.

## The Three Safeties

Midori was built on a foundation of "three safeties" that extended Singularity's approach:

### 1. Type Safety

Prevents treating memory contrary to its declared type:
- No invalid casts
- No type confusion
- Compiler-enforced type invariants

### 2. Memory Safety

Prevents access to invalid memory:
- No buffer overflows
- No use-after-free
- No dangling pointers
- No uninitialized memory access

### 3. Concurrency Safety

**This was Midori's major extension beyond Singularity.**

Prevents data races and concurrent access bugs:
- No two threads could see the same object as mutable simultaneously
- "Isolation" - objects belonged to specific contexts
- Permission-based aliasing control

```
Midori's concurrency rule:
"No two threads sharing an address space were permitted
to see the same object as mutable at the same time."
```

## Safe Concurrency Model

### Actor-Based Architecture

Midori adopted an actor-based model where:
- Fine-grained actors served as isolated units of state
- Actors communicated through safe, asynchronous messages
- Inspired by CSP (Communicating Sequential Processes) and Erlang

### Async/Await Foundation

Midori pioneered "asynchrony everywhere":
- All I/O was asynchronous by default
- Zero-copy I/O was the norm
- No blocking operations in the common path

This influenced C#'s async/await feature.

### Permission System

Objects had explicit permissions:
- `readonly` - Cannot be mutated
- `mutable` - Can be mutated by owner
- `isolated` - Only one reference exists

This enabled compiler verification of thread safety.

## Error Model

Midori developed a sophisticated error model that distinguished between:

### Bugs (Abandonment)

Programming errors that cannot be recovered from:

```
Bug triggers:
- Null pointer dereference
- Array out-of-bounds
- Invalid cast
- Divide by zero
- Arithmetic overflow
- Contract violations
- Assertion failures
```

Response: **Immediate process termination ("abandonment")**

Rationale: After a bug, data structures may be corrupted. Continuing risks worse outcomes.

### Recoverable Errors

Expected failures that programs should handle:

```
Recoverable errors:
- File not found
- Network timeout
- Permission denied
- Invalid user input
```

Response: **Typed, checked exceptions**

### Contracts

Contracts provided compile-time verification of preconditions, postconditions, and invariants:

```csharp
void Register(string name)
    requires !string.IsEmpty(name)
    ensures this.registered
{
    // Implementation
}
```

~90% of what would be exceptions in C#/Java became preconditions instead.

### Non-Null by Default

All types were non-nullable by default:
- `T` - Non-null type
- `T?` - Nullable type (must be checked before use)

This eliminated an entire class of null pointer bugs.

### Range Types

Numeric types could specify valid ranges:

```csharp
int<0..100> percentage;  // Compiler enforces 0-100
```

Overflow/underflow detected at compile time.

## Process Model Extensions

### Lightweight Processes

Midori extended Singularity's SIPs with:
- Even lighter-weight process creation
- Built-in supervision trees (like Erlang)
- Automatic restart policies
- Resource quotas per process

### Capabilities

Each process had explicit capabilities:
- Declared in manifest
- Verified at install time
- Cannot be expanded at runtime
- Fine-grained (specific files, specific ports, etc.)

### Distributed Processes

Midori explored processes spanning multiple machines:
- Same channel abstraction worked across network
- Location transparency
- Failure handling for network partitions

## Performance Insights

Midori demonstrated that safety doesn't require sacrificing performance:

> "Dispelling the false dichotomy between safety and performance"

Key findings:
- Safe code can be as fast as unsafe code with proper optimization
- Eliminating defensive runtime checks recovers overhead from safety checks
- Zero-copy I/O eliminates major bottleneck
- Async everywhere eliminates thread/context-switch overhead

## Language Features (M#)

M# (Midori's language) included:

### Slice Types

Safe, efficient access to portions of buffers:

```csharp
// No copying, bounds-checked, cannot outlive source
slice<byte> portion = buffer[10..20];
```

### First-Class Functions with Effect Tracking

Functions declared their effects:
- Can allocate?
- Can throw?
- Can perform I/O?

Compiler verified effect correctness.

### Structural Typing

Where appropriate, types matched by structure rather than name, enabling:
- Better generics
- More flexible composition
- Less boilerplate

## Relevance to Linux SIP Implementation

### Directly Applicable

| Midori Concept | Linux Application |
|----------------|-------------------|
| Three safeties | Rust provides all three |
| Async I/O | io_uring already exists |
| Abandonment | Fast SIP termination |
| Contracts | Rust traits + const generics |
| Non-null types | Rust Option type |
| Capabilities | Seccomp + capability-based design |

### Requires Adaptation

| Midori Concept | Linux Challenge |
|----------------|-----------------|
| Concurrency safety | Rust Send/Sync helps, but not OS-enforced |
| Range types | No direct Rust equivalent (could add) |
| Effect tracking | Not in mainstream Rust |
| Distributed processes | Would need new infrastructure |

### Key Insights for Linux Implementation

1. **Concurrency safety matters as much as memory safety** - A Linux SIP system should consider Rust's Send/Sync traits as a foundation but may need additional enforcement.

2. **Abandonment is practical** - Midori proved that fail-fast is viable for real systems. Linux SIPs should embrace this model.

3. **Contracts reduce bug surface** - Even without language support, Rust's type system and traits can encode many contract-like invariants.

4. **Async is fundamental** - A Linux SIP system should build on io_uring and async Rust for I/O.

5. **Zero-copy is achievable** - Channel-based ownership transfer can provide zero-copy IPC on Linux.

## What Happened to Midori?

The project was discontinued around 2015, but its influence persists:

### Direct Influence on .NET/C#
- Async/await pattern
- Non-nullable reference types (C# 8.0)
- Span<T> (similar to slices)
- ValueTask and low-allocation patterns
- .NET Native ahead-of-time compilation

### Broader Influence
- Rust incorporates many similar concepts
- WebAssembly follows similar isolation model
- Modern cloud architectures echo Midori's process model

### Team Dispersal

Many Midori team members moved to:
- TypeScript/JavaScript teams
- Azure infrastructure
- .NET Core development
- Other Microsoft research projects

Their expertise influenced these subsequent projects.

## Sources

- [Joe Duffy - Blogging about Midori](https://joeduffyblog.com/2015/11/03/blogging-about-midori/)
- [Joe Duffy - A Tale of Three Safeties](https://joeduffyblog.com/2015/11/03/a-tale-of-three-safeties/)
- [Joe Duffy - The Error Model](https://joeduffyblog.com/2016/02/07/the-error-model/)
- [Joe Duffy - Safe Native Code](https://joeduffyblog.com/2015/12/19/safe-native-code/)
- [Midori (operating system) - Wikipedia](https://en.wikipedia.org/wiki/Midori_(operating_system))
- [Understanding Microsoft Midori](https://www.siberoloji.com/understanding-microsoft-midori-the-ambitious-operating-system-that-could-have-been/)
