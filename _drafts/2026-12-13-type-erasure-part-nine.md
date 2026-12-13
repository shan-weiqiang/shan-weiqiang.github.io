---
layout: post
title: "Type Erasure IX — From Compile-Time to Link-Time Decoupling"
date: 2026-12-13 12:00:00 +0800
tags: [cpp, type-erasure, linking, plugins]
---

**One interface, many implementations.** Behavioral type erasure lets client code express an operation whose meaning is fixed by a shared interface and whose implementation is supplied by the object it receives. The client knows which operation to request. The code that binds the object knows which function will perform it. [Part VIII — Final Thoughts]({% post_url 2026-07-05-type-erasure-part-eight-final-thoughts %})

![At compile time, client and provider both depend on the interface. At plugin load time, the provider registers a factory with the host. At invocation, the client calls the bound implementation through the interface.](/assets/images/type-erasure-dependencies.svg)

## The interface is where the dependency inverts

Start with the operations the client's common logic needs. Their signatures, behavior, and ownership rules form the interface. The client compiles against those requirements. Each provider depends on the same contract to supply an implementation, directly or through an adapter.

That is **dependency inversion**. A direct source dependency from client to provider becomes two dependencies pointing toward the interface. Control still passes from the client into provider code when an operation runs. The source dependency on a concrete type stays on the provider side, where that type is known. A new implementation can therefore be compiled against the existing contract after the client has shipped.

## Runtime dispatch makes independent compilation possible

A user-defined operation table makes the mechanism explicit. Each slot has a signature known to the client. When an erased handle is constructed, the binding code pairs the object's state with the table for its concrete type. At invocation, the client selects the slot for the requested operation and calls its function pointer with the bound state. The same compiled call site can reach any implementation that satisfies the contract. [Part II — std::function]({% post_url 2025-06-30-type-erasure-part-two %})

An abstract C++ base class with virtual functions expresses the same arrangement through the language. The client calls a declared virtual member through a base pointer or reference. The object's dynamic type determines the final overrider. Common C++ ABIs implement this dispatch with a virtual table containing callable entries. C++ specifies which override runs and leaves the table layout and generated call sequence to the implementation.

## Factory registration extends isolation to the host link

Dispatch answers a question about an object the client **already has**. A separate dependency can arise when the host **creates** that object. If the host directly calls a provider's factory by name, its link still needs that factory symbol, even when every subsequent call uses the erased interface.

With plugin registration, the host links against its loader and registration contract. At runtime, it loads a provider using `dlopen`, finds an agreed registration entry point using `dlsym`, and calls it. The provider registers a factory address. Calling that factory later yields an object bound to the provider's operations. Both sides must agree on the binary interface, and the library must remain loaded while its factories or objects can still call into it. [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html) · [dlsym(3)](https://man7.org/linux/man-pages/man3/dlsym.3.html)

The two boundaries follow from moving two decisions. Binding operations behind the interface lets the **client compile** without the concrete type. Discovering the factory through registration lets the **host link** without the concrete provider. Adding a compatible implementation can then leave both the client object code and the host executable intact.
