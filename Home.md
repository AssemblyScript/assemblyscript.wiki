<h2>What <em>exactly</em> is AssemblyScript?</h2>

AssemblyScript compiles a **strictly-typed subset** of [TypeScript](https://www.typescriptlang.org/) (a typed superset of JavaScript) to WebAssembly ahead of time. It is not really a language on its own, though it provides several new WebAssembly-specific [types](./Types) and [built-ins](./Built-ins), but rather a very similar dialect on top of a compiler variant that integrates with [Binaryen](https://github.com/WebAssembly/binaryen), Emscripten's WebAssembly backend, instead.

It is both possible to write [close-to-the-metal WebAssembly](./WebAssembly-to-TypeScript-Cheat-Sheet) as well as [portable code](./Writing-portable-code) that compiles to WebAssembly using [`asc`](./Using-the-CLI) **and** JavaScript using `tsc`. As the syntax is just TypeScript, existing tooling can be used in development as well (e.g. for syntax highlighting and refactoring) and common code can easily be shared between the two compilers.

Note, though, that it is unlikely that existing TypeScript code "just works" with the AssemblyScript compiler because the code is not strict enough (yet). Remember, TypeScript is a superset of JavaScript, while AssemblyScript drops a significant amount of the dynamicness of JavaScript. However, when taking care of the [limitations](./Limitations), programs that are relatively strict already can be made compatible with the AssemblyScript compiler.

In order to support working with classes and their instances, AssemblyScript includes an as-minimal-as-reasonable [managed runtime](./Runtime) in your program on top of otherwise [static memory](./Memory) alongside each binary. This is likely to receive more options once [WebAssembly GC](https://github.com/WebAssembly/gc) becomes available, but enables users to build something working today and, in the future, to use AssemblyScript in scenarios where the host doesn't provide GC capabilities, like non-web embeddings.

Integrating with Binaryen provides rich validation, optimization (for size and/or speed) and output (WebAssembly text and binary format, asm.js, [source maps](./Debugging#using-source-maps)) capabilities on top of that.

For more details, feel free to discover the sections linked above and in the sidebar, or, to get a general feeling, take a look at our collection of frequently asked [questions and their answers](./Questions-and-answers).