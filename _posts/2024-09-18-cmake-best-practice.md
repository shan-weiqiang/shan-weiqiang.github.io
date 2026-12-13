---
layout: post
title:  "CMake Best Practices"
date:   2024-09-18 09:22:46 +0800
tags: [cpp, build-systems]
---

It has been a long time since I want to summarize the usage of CMake and give a best practice for using it. Recently I have time to read the book: [Professional CMake: A Practical Guide](https://crascit.com/), and it's time to do this. CMake is complex and easy at the same time: it's complex because what it tries to solve is complex; it's easy because once we know how to use it and familiar with the best practice, it's basically repitition afterwards. So the key here is to have a model for repetition, which I try to give here. 

All code can be found at repo: [best_practice_lib](https://github.com/shan-weiqiang/cmake/tree/main/best_practice_lib). 

The diagram groups the public targets by component and shows their dependencies.

![Components and target dependencies in bp](/assets/images/cmake_best_practice.png)

The package author defines the components in `Config.cmake.in` and chooses which export sets each component needs. For example, the `Math` component loads two sets:

```text
bp (package)
└── Math (requested component)
    ├── JSON (export set)
    │   └── nlohmann::json
    └── MULTI_COMP_MATH (export set)
        ├── Math::multi
        └── Math::divide
```

The `Json` component also uses the `JSON` export set. The author groups targets with `install(TARGETS ... EXPORT ...)`. CMake generates the import files with `install(EXPORT ...)`, and including a set's main file imports all its targets.

On Linux, an installation built without a named configuration looks like this:

```shell
➜  install git:(main) tree                                     //<install folder>
.
├── bin                                                        //executables folder
│   ├── computer -> computer-1.0.0
│   └── computer-1.0.0
├── include                                                    // header files folder
│   ├── caculator
│   │   └── caculator.h
│   ├── divide
│   │   └── divide.h
│   ├── json.hpp
│   └── multi
│       └── multi.h
└── lib
    ├── cmake                                                   // folder for cmake scripts
    │   └── bp
    │       ├── bpConfig.cmake                                  // package level cmake
    │       ├── bpConfigVersion.cmake                           // package level version cmake(package only)
    │       └── exports
    │           ├── CaculatorTargets.cmake
    │           ├── CaculatorTargets-noconfig.cmake
    │           ├── ComputerTargets.cmake
    │           ├── ComputerTargets-noconfig.cmake
    │           ├── JsonTargets.cmake
    │           ├── MathTargets.cmake
    │           └── MathTargets-noconfig.cmake
    ├── libCaculator.so -> libCaculator.so.3                    // libraries in unix version format  
    ├── libCaculator.so.3 -> libCaculator.so.3.2.1
    ├── libCaculator.so.3.2.1
    ├── libdivide.so -> libdivide.so.3
    ├── libdivide.so.3 -> libdivide.so.3.2.1
    ├── libdivide.so.3.2.1
    ├── libmulti.so -> libmulti.so.3
    ├── libmulti.so.3 -> libmulti.so.3.2.1
    └── libmulti.so.3.2.1
```

The project chooses the `exports/` directory. The install rules write the files there, and `bpConfig.cmake` loads them relative to its own location. In the install rules, `COMPONENT MATH` labels the generated export files for selective installation. The library files referenced by those exports are installed by the `MULTI` and `DIVIDE` rules.

A client can request the `Caculator` component and link its imported target:

```cmake
find_package(bp 2.1.0 EXACT REQUIRED COMPONENTS Caculator)
target_link_libraries(app PRIVATE Math::Caculator)
```
Examples can be found at: [best_practice_client](https://github.com/shan-weiqiang/cmake/tree/main/best_practice_client)

What really matters:

- CMake finds `bpConfig.cmake` and passes it the requested component names. For `Caculator`, the package config finds the external `foonathan_memory` dependency and loads `JsonTargets.cmake`, `MathTargets.cmake`, and `CaculatorTargets.cmake` in that order. Linking `Math::Caculator` then propagates its public link dependencies to the client.
- Support `QUIET` option for package

Detailed usage and their nationale are given inside the repo as comments. The repo will be continously updated in the future, such as `ctest`, `cpack` will be added.
