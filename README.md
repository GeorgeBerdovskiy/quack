# Quack

Modern systems language built in public.

## What is Quack?

Quack is meant to be a flexible systems language that caters to every developer. It will have a few unique features I wish already existed in other languages.

### Minimal Primitives

In my opinion, too many primitives are a bad thing. Can you list off every single primitive in the Rust standard library? Can you tell me the layout and behavior of each primitive? Probably not.

In Quack, there are only **three** primitives - bits, arrays of unknown size, and arrays with a known size.

Everything else builds on top of those primitives, making it explicit that an `I32` is nothing more than an array of 32 bits.

And if you want to operate on individual bits directly, you can! No need to deal with masks, offsets, and so on. The compiler will handle the rest.

This also makes types far more transparent. If you care about performance, you may need to figure out the layout of a particular type. In my experience, that is difficult to do in modern systems languages. Since everything in Quack is explicitly either a bit or an array of bits, that _should_ be easier to do.

### No C Dependence

This may be a deal breaker, but Quack and any official packs it provides **will not depend on C code** due to security issues. In the future, it will provide some kind of interoperability layer, but it will be carefully thought out to prevent memory issues from other languages from leaking into Quack.

### Memory Safety via Regions

Memory safety is an absolute requirement. Although I love Rust and its memory model makes sense to me, I recognize that for many software developers, lifetimes and ownership are abstract concepts and difficult to reason about.

Thus, I aim to build Quack on top of **region-based memory management.** It takes the abstract concept of lifetimes from Rust and makes it physical. In theory, programmers who really care about minimizing their memory footprint will be able to do so with clever memory management techniques, while developers who are okay with using more memory than necessary can keep things simple and not even worry about it.


### Maximal Macros (Patterns)

Have you ever wanted to combine the syntax of several different languages, or to make your own entirely? I certainly have. In Quack, you will be able to, because almost everything is either a macro definition or a macro application! I will actually call these "patterns" because it sounds better.

Users will be able to download "language packs" that provide collections of pattern and type definitions necessary for Quack to feel almost exactly like an entirely different language.

For example, if you really like Go syntax, there will be a Go pack that lets you write (mostly) in Go. Likewise for Python.
