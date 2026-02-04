# Software Isolated Processes (SIPs) in Singularity OS

## Overview

Software Isolated Processes (SIPs) are the fundamental process abstraction in Microsoft Research's Singularity operating system. Unlike traditional OS processes that rely on hardware memory protection (MMU, page tables, privilege rings), SIPs achieve isolation through **software verification and language safety**.

This document provides a comprehensive technical analysis of SIPs based on the Singularity RDK 2.0 source code and Microsoft Research publications.

## What is a SIP?

A SIP is an OS process that:

1. **Runs in a closed object space** - Two SIPs cannot simultaneously access the same object
2. **Runs in a closed code space** - Cannot dynamically load or generate code
3. **Does not rely on hardware protection** - Isolation enforced by language safety and static verification
4. **Has its own garbage collector** - Independent memory management per process
5. **Communicates via typed channels** - All IPC through contract-verified message passing

### Key Distinction from Traditional Processes

| Aspect | Traditional Process | SIP |
|--------|--------------------|----|
| Isolation Mechanism | Hardware MMU, page tables | Language safety, static verification |
| Address Space | Separate virtual address space | Can share address space (software isolated) |
| Privilege Level | Ring 3 (user mode) | Can run in Ring 0 (kernel mode) |
| Context Switch Cost | Expensive (TLB flush, page table switch) | Cheap (function call boundary) |
| IPC | System calls, shared memory, pipes | Typed channels with verified contracts |
| Code Loading | Dynamic linking supported | Sealed - no dynamic code |
| Memory Safety | Runtime checks via hardware | Compile-time verification |

## Architecture

### Process Model (from `Process.cs`)

The Singularity kernel maintains a global process table with a maximum of 1024 processes:

```csharp
// From base/Kernel/Singularity/Process.cs
internal const int maxProcesses = 1024; // Must be power of 2 >= 64
public static Process[] processTable;
private static SpinLock processTableLock;
```

Each SIP has:
- **HandleTable**: Manages kernel handles owned by the process
- **ProcessPrivileges**: Controls access to privileged operations
- **Memory tracking**: Allocated/freed memory accounting
- **Thread collection**: Threads owned by the process
- **Channel endpoints**: IPC communication points

### Privilege Model

SIPs have a minimal privilege model. From `ProcessPrivileges`:

```csharp
public enum Operations
{
    None = 0,
    DisableInterrupts = 1, // Only for drivers
}
```

Most SIPs run with `Operations.None` - only special driver SIPs can disable interrupts. This is enforced by the kernel-side `PrivilegedGate`.

### Protection Domains

While SIPs can run in a single address space, Singularity also supports optional hardware isolation via Protection Domains (from `ProtectionDomain.cs`):

```csharp
// A protection domain consists of:
// - An address space
// - A communication heap (SharedHeap)
// - A general-purpose memory range (VirtualMemoryRange)
// A protection domain can host multiple SIPs
```

Configuration determines whether SIPs use separate address spaces:

```csharp
private static bool useSeparateAddressSpaces;
// Controlled via XML policy with 'separateAddressSpace' attribute
```

## Isolation Mechanisms

### 1. Language-Based Type Safety

Singularity code is written in **Sing#**, a type-safe dialect of C#. The compiler enforces:

- No pointer fabrication
- No unsafe memory access
- No type confusion
- Array bounds checking
- Null reference checking

### 2. Bytecode Verification

At installation time (not just compile time), a **bytecode verifier** checks:

- Heap memory safety
- Exchange heap linear type discipline
- Channel contract compliance
- Kernel ABI agreement
- No privileged instructions in untrusted code

This provides defense-in-depth beyond compiler guarantees.

### 3. Sealed Processes

SIPs are "sealed" - they cannot:
- Load libraries dynamically
- Modify their own code
- Share memory with other SIPs
- Execute dynamically generated code

This enables static analysis and verification of all code that will ever run in a SIP.

### 4. Linear Types for Ownership Transfer

Data passed between SIPs uses **linear types** - each object has exactly one owner at any time. When data is sent over a channel, ownership transfers atomically:

```
[SIP A owns object X] --send--> [SIP B now owns object X, A cannot access]
```

## Inter-Process Communication: Channels

### Channel Architecture

From `EndpointCore.cs`, each channel has two endpoints:

```csharp
public struct EndpointCore
{
    private DeliveryHandle deliveryHandle;      // Message delivery mechanism
    private AutoResetEventHandle messageEvent;   // Send signaling
    private bool cachedClosed;                   // Closed flag
    private int cachedOwnerProcessId;            // Owning process
    private int cachedChannelId;                 // Channel identifier
    private Allocation* cachedPeer;              // Peer endpoint pointer
}
```

Key design: The kernel maintains **trusted shadow copies** of endpoint state. User-visible fields are "cached" and untrusted - the kernel always uses its authoritative copy.

### Contract-Based Communication

Channels are typed by **contracts** that specify:

1. **Message types** - What data can be sent
2. **State machine** - Valid sequences of messages
3. **Roles** - Importer (Imp) vs Exporter (Exp)

Example contract structure:
```
contract ProcessContract {
    // States
    state Start one { ... }
    state Ready { ... }

    // Message types and transitions
    // Compiler verifies all paths handle all messages
}
```

### Exchange Heap (SharedHeap)

Data transferred between SIPs goes through the **Exchange Heap** (from `SharedHeap.cs`):

```csharp
// Non-garbage collected heap for memory transferred between processes.
// Supports explicit Allocate/Free of arbitrary sizes.
// Ownership can be transferred between owners.
// A region may have multiple owners (for sharing).
```

Features:
- Not garbage collected (explicit management)
- Regions can be split/merged
- Ownership tracking per region
- Reference counting for small regions
- Bucket-based allocation (8 buckets: 16 to 2048 bytes)

## Memory Management

### Per-SIP Garbage Collection

Each SIP has its own GC, enabling:
- Independent collection schedules
- No system-wide GC pauses
- Clean process termination (reclaim all memory without GC)

### Memory Tracking

From `Process.cs`:

```csharp
public void Allocated(UIntPtr bytes)  // Track allocation
public void Freed(UIntPtr bytes)      // Track deallocation
public UIntPtr AllocatedMemory        // Current usage
public UIntPtr PeakAllocatedMemory    // Peak usage
```

## Performance Characteristics

### Advantages

1. **Cheap process creation** - No page tables to create, no MMU setup
2. **Fast context switches** - No TLB flushes when processes share address space
3. **Efficient IPC** - Channel messages are pointer transfers, not copies
4. **No kernel crossing overhead** - SIPs can run in Ring 0

### Measured Costs

From research papers:
- **Safety tax**: ~4.7% CPU overhead from bounds checking and null checks
- **Hardware isolation overhead**: ~37.7% when using separate address spaces
- Channel operations benchmarked as comparable to function calls

## Code References

Key implementation files in the Singularity RDK:

| File | Purpose |
|------|---------|
| `base/Kernel/Singularity/Process.cs` | Core SIP implementation |
| `base/Kernel/Singularity/ProtectionDomain.cs` | Optional hardware isolation |
| `base/Kernel/Singularity/Memory/SharedHeap.cs` | Exchange heap for IPC |
| `base/Kernel/Singularity/Channels/EndpointCore.cs` | Channel endpoints |
| `base/Kernel/Singularity/Channels/DeliveryImpl.cs` | Message delivery |
| `base/Kernel/Singularity/PrivilegedGate.cs` | Privilege enforcement |

## Design Documents

The `docs/Design Notes/` directory contains detailed specifications:

- **SDN4**: Process Model
- **SDN5**: Channel Contracts
- **SDN6**: Exchangeable Types
- **SDN9**: Security Model
- **SDN25**: Bytecode Verifier
- **SDN29**: Hardware Process Isolation

## Research Papers

- "Singularity: Rethinking the Software Stack" (SIGOPS OSR 2007)
- "Sealing OS Processes to Improve Dependability and Safety" (EuroSys 2007)
- "Language Support for Fast and Reliable Message-based Communication" (EuroSys 2006)
- "Deconstructing Process Isolation" (MSPC 2006)

## Sources

- [Singularity - Microsoft Research](https://www.microsoft.com/en-us/research/project/singularity/)
- [Singularity Overview Technical Report](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/10/tr-2005-135.pdf)
- [CS 261 Notes on Singularity](https://read.seas.harvard.edu/~kohler/class/cs261-f11/singularity.html)
- [Singularity: Rethinking the Software Stack (Paper)](https://courses.cs.washington.edu/courses/cse551/15sp/papers/singularity-osr07.pdf)
