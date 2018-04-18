<p align="center">
<img src="https://s.gravatar.com/avatar/f105de3decfafc734b8eabe9a960b25d?size=128" />
<h2 align="center">What <em>exactly</em> is AssemblyScript?</h2>
</p>

AssemblyScript compiles a strictly-typed subset of TypeScript (a typed superset of JavaScript) to WebAssembly ahead of time (see: [Limitations](./Limitations)). It's not really a language on its own, though it provides several new WebAssembly-specific [types](./Types) and [built-ins](./Built-in-functions), but rather a compiler-variant for the same thing that integrates with Binaryen, Emscripten's WebAssembly backend, instead.

It's both possible to write [portable code](./Writing-portable-code) that compiles to WebAssembly using [`asc`](./Using-the-CLI) **and** JavaScript using `tsc`, as well as [close-to-the-metal WebAssembly](./WebAssembly-to-TypeScript-Cheat-Sheet).

Integrating with Binaryen provides rich validation, optimization (for size and/or speed) and output (WebAssembly text and binary format, asm.js, [source maps](./Debugging#using-source-maps)) capabilities on top of that.