---
layout: single
title: "C++ - Generating an N-Parameter Constructor with Token Injection Instead of Parameter Packs (Ruslan Arutyunyan, C++Now 2026)"
date: 2026-12-27 14:00:00.000000000 -05:00
type: post
parent_id: "0"
published: true
password: ""
status: publish
categories:
  - cpp
  - reflection
  - metaprogramming
  - api-design
permalink: "2026/12/27/cpp-who-needs-parameter-packs-ruslan-arutyunyan"
---

{% raw %}
[Lightning Talk: Who Needs Parameter Packs? - Ruslan Arutyunyan - C++Now 2026](https://www.youtube.com/watch?v=EKmOt7j9T-Q) (no slides; live-coded on Compiler Explorer)

Sometimes you want a constructor with *exactly N* parameters of *one fixed type*, so callers can write bare braced lists like `{1, 2}`. A parameter pack can't give you that, and the usual fix is an `index_sequence` trick. In a six-minute lightning talk, Ruslan writes the constructor as a loop instead, using **token-sequence injection**, a proposed reflection feature that comes after C++26.

The running example comes from oneTBB: a `blocked_range` is a `[b, e)` interval plus a grain size, and `blocked_nd_range<T, N>` holds N of them. The goal:

```cpp
blocked_nd_range<int, 3> b1{blocked_range{1, 2}, {3, 4}, {5, 6}};  // mix
blocked_nd_range<int, 2> b2{{1, 2}, {1, 2}};                        // braced lists only
```

The first three listings share this header:

```cpp
// scaffolding.hpp
#pragma once
#include <cstddef>

template <typename T>
struct blocked_range {
    T b;
    T e;
    std::size_t gs = 1;  // grain size
};
```

## Case 1: plain aggregate — braced lists are "excess elements"

```cpp
#include <array>
#include <iostream>
#include "scaffolding.hpp"

template <typename T, std::size_t N>
struct blocked_nd_range {
    std::array<blocked_range<T>, N> arr;  // plain aggregate, no constructor
};

int main() {
    blocked_nd_range<int, 2> a{blocked_range{1, 2}, blocked_range{3, 4}};  // OK: brace elision
    blocked_nd_range<int, 2> b{{{{1, 2}, {3, 4}}}};                       // OK, but look at it
    // blocked_nd_range<int, 2> c{{1, 2}, {3, 4}};  // error: excess elements in struct initializer
    std::cout << a.arr[1].b << ' ' << b.arr[1].b << '\n';                  // prints 3 3
}
```

`std::array` is an aggregate wrapping a C array, so the first `{1, 2}` is taken as the initializer for the whole `std::array`, and `{3, 4}` has nowhere to go. Clang says `excess elements in struct initializer`, which is the same error that is on Ruslan's screen at the start of the demo. Brace elision only helps when every element names its type.

## Case 2: variadic constructor — `{1, 2}` has no type to deduce

```cpp
#include <array>
#include <concepts>
#include <iostream>
#include "scaffolding.hpp"

template <typename T, std::size_t N>
struct blocked_nd_range {
    std::array<blocked_range<T>, N> arr;

    template <typename... Rs>
        requires(sizeof...(Rs) == N && (std::convertible_to<Rs, blocked_range<T>> && ...))
    blocked_nd_range(Rs... rs) : arr{rs...} {}
};

int main() {
    blocked_nd_range<int, 2> a{blocked_range{1, 2}, blocked_range{3, 4}};  // OK
    // blocked_nd_range<int, 2> c{{1, 2}, {3, 4}};  // error: no matching constructor -- {1, 2} has no type to deduce
    std::cout << a.arr[1].b << '\n';                                       // prints 3
}
```

A braced-init-list is not an expression and has no type, so template argument deduction for `Rs...` fails on it. The `requires` clause never runs. **A pack can't say "N parameters, all of type `blocked_range<T>`"**: as soon as the parameter types are deduced, braced lists stop working.

## Case 3: today's fix — expand an `index_sequence` into N non-template parameters

```cpp
#include <array>
#include <iostream>
#include <utility>
#include "scaffolding.hpp"

template <std::size_t, typename T>
using always = T;  // ignore the index, keep the type

template <typename T, std::size_t N, typename = std::make_index_sequence<N>>
struct blocked_nd_range_base;

template <typename T, std::size_t N, std::size_t... Is>
struct blocked_nd_range_base<T, N, std::index_sequence<Is...>> {
    std::array<blocked_range<T>, N> arr;

    blocked_nd_range_base(always<Is, blocked_range<T>>... rs) : arr{rs...} {}  // N non-template params
};

template <typename T, std::size_t N>
struct blocked_nd_range : blocked_nd_range_base<T, N> {
    using blocked_nd_range_base<T, N>::blocked_nd_range_base;
};

int main() {
    blocked_nd_range<int, 3> b1{blocked_range{1, 2}, {3, 4}, {5, 6}};  // mixed
    blocked_nd_range<int, 2> b2{{1, 2}, {1, 2}};                        // braced lists only
    // blocked_nd_range<int, 2> b3{{1, 2}};  // error: no matching constructor (needs exactly 2)
    std::cout << b1.arr[2].b << ' ' << b2.arr[1].e << '\n';             // prints 5 2
}
```

This is roughly what Ruslan's main talk built with template metaprogramming. `always<Is, blocked_range<T>>...` uses the pack only to *count*, so each expanded parameter has the concrete type `blocked_range<T>`, and a braced list can initialize it. It works in C++20, but it needs a base class, a defaulted template parameter, and an inherited constructor just to repeat a type N times.

## Case 4: token injection — write the constructor with a `for` loop

```cpp
#include <array>
#include <cstddef>
#include <iostream>
#include <meta>

template <typename T>
struct blocked_range {
    T b;
    T e;
    std::size_t gs = 1;
};

template <typename T, std::size_t N>
struct blocked_nd_range {
    std::array<blocked_range<T>, N> arr;

    consteval {
        auto params = std::meta::list_builder(^^{,});  // comma-separated token list
        auto args   = std::meta::list_builder(^^{,});
        for (std::size_t i{}; i < N; ++i) {
            auto name = std::meta::id("p", i);         // p0, p1, p2, ...
            params += ^^{ blocked_range<T> \(name) };  // "blocked_range<T> p0"
            args   += ^^{ \(name) };                   // "p0"
        }
        std::meta::queue_injection(^^{
            blocked_nd_range(\(params)) : arr{\(args)} {}
        });
    }
};

int main() {
    blocked_nd_range<int, 3> b1{blocked_range{1, 2}, {3, 4}, {5, 6}};  // mixed
    blocked_nd_range<int, 2> b2{{1, 2}, {1, 2}};                        // braced lists only
    // blocked_nd_range<int, 2> b3{{1, 2}};  // error: no matching constructor
    std::cout << b1.arr[2].b << ' ' << b2.arr[1].e << '\n';             // prints 5 2
}
```

This is the code from the talk, unchanged except for formatting and the `main`. It runs on Compiler Explorer's **x86-64 clang (barry prototypes)** with `-std=c++26 -freflection` and prints `5 2`. Uncommenting `b3` gives `no matching constructor`, the same as Case 3.

How it works:

- `consteval { ... }` is a block that runs at compile time inside the class body.
- `^^{ ... }` is a **token sequence**: unparsed tokens, not a reflection of an entity. `std::meta::list_builder(^^{,})` collects token sequences joined by commas.
- `std::meta::id("p", i)` makes the identifier `p0`, `p1`, … and `\(name)` splices it into a token sequence. `\(params)` splices a whole token list.
- `std::meta::queue_injection` pastes the finished tokens into the class as a member declaration, here `blocked_nd_range(blocked_range<T> p0, blocked_range<T> p1, …) : arr{p0, p1, …} {}`.

The generated constructor is an ordinary non-template one, so the braced-list problem from Case 2 never comes up, and there's no base class or `index_sequence` as in Case 3. The code says what it does: **for each i, add a parameter**.

### This is not C++26

C++26 reflection (P2996) can inspect a class and define an aggregate's members, but it cannot inject arbitrary declarations. Token sequences come from Barry Revzin's later proposal (P3294, "Code Injection with Token Sequences"). On the P2996 Clang (`clang_bb_p2996`), Case 4 stops at the first line of the block: `no member named 'list_builder' in namespace 'std::meta'`. Ruslan says it himself: "this is not even C++". Read it as a preview of where reflection is going.

## Summary

| Form | `{1, 2}` args | Exactly N enforced | Needs |
|---|---|---|---|
| Aggregate `std::array` member | ❌ excess elements | ❌ (fewer is fine) | C++11 |
| `template <class... Rs>` ctor | ❌ can't deduce | ✅ via `requires` | C++20 |
| `index_sequence` + `always<I, T>...` base | ✅ | ✅ | C++20, a base class + inherited ctor |
| `consteval` + token injection | ✅ | ✅ | P3294 (Barry's Clang fork only) |

- A braced-init-list has no type, so any parameter whose type is **deduced** rejects it. To accept `{1, 2}`, the parameter type has to be concrete.
- Packs are for "any number of any types". For "exactly N of type X", the pack in Case 3 is only there as a counter.
- `template <std::size_t, class T> using always = T;` is the shortest way to do that today.
- Token injection lets you write generated declarations the way you'd write them by hand, inside a `for` loop. It needs a post-C++26 proposal; today it runs only in Barry Revzin's Clang fork (on Compiler Explorer).
{% endraw %}
