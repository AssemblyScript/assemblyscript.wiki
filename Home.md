<p align="center">
<img src="https://s.gravatar.com/avatar/f105de3decfafc734b8eabe9a960b25d?size=128" />
<h2 align="center">What <em>exactly</em> is AssemblyScript?</h2>
</p>

AssemblyScript subsets TypeScript's syntax and semantics so programs written using this subset can be compiled to WebAssembly ahead of time (see: [Limitations](./Limitations)). It's not really a language on its own, though it provides several new WebAssembly-specific [types](./Types) and [built-ins](./Built-in-functions), but rather a compiler-variant for the same thing that compiles to Binaryen IR instead.

As a result, it's both possible to write [portable code](./Writing-portable-code) that compiles to WebAssembly using [`asc`](./Using-the-CLI) **and** JavaScript using `tsc`, as well as [close-to-the-metal WebAssembly](./WebAssembly-to-TypeScript-Cheat-Sheet). Yet, the compiler doesn't force a programmer to do either of this, so mixing things up is perfectly possible as well.

Direct integration with Binaryen provides a heap of advantages as well. Generated code can be properly validated for example, optimized for speed and/or size depending on a project's requirements, emitted in various output formats including [source map](./Debugging#using-source-maps) generation, and all this without the overhead of piping outputs through multiple tools.

At this point in time, [some things work pretty well](./Status-and-Roadmap) already, while others are still in the works.