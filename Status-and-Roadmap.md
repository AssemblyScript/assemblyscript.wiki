**NOTE:** Current state of development is also tracked in [GitHub projects](https://github.com/AssemblyScript/assemblyscript/projects).

---

Most importantly: While the [initial prototype](https://github.com/AssemblyScript/prototype) had some preliminary support for memory management through linking with a [C-based runtime](https://github.com/AssemblyScript/runtime) and thus strings, arrays and classes, these features are not yet implemented in AssemblyScript NEXT.

See also: [Status / roadmap](https://github.com/AssemblyScript/assemblyscript/issues/1)

Roadmap
-------

- [ ] Get a memory allocator/GC combo up and running
- [ ] Write more tests and fix what's revealed

Feature status
--------------

**Tokenization and parsing**
 - [x] Core and everything below
 - [ ] Template strings

**Types**
  - [x] Core types
    - [x] Integers
    - [x] Floats
    - [x] Pointer-likes
    - [x] Inference
  - [x] Generics
    - [ ] Constraints
    - [ ] Inference
      - [x] For built-ins
  - [ ] Class types
    - [x] Basics
  - [ ] Function types

**Expressions**
  - [x] Literals
    - [x] Integers
    - [x] Floats
    - [x] Strings
    - [ ] Arrays
    - [ ] Objects (TBD)
  - [x] Unary
    - [x] Prefix
      - [x] Negate
      - [x] Invert
      - [x] Increment
      - [x] Decrement
    - [x] Postfix
      - [x] Increment
      - [x] Decrement
  - [x] Binary
    - [x] Less-than/-equals
    - [x] Greater-than/-equals
    - [x] Not-/Equals
    - [x] Addition/Subtraction
      - [x] Compound
    - [x] Multiplication
      - [x] Compound
    - [x] Division
      - [x] Compound
    - [x] Remainder
      - [x] Compound
      - [ ] Float modulus / fmod (TBD)
    - [x] Shifts
      - [x] Signed
      - [x] Unsigned
    - [x] Bitwise
      - [x] And
      - [x] Or
      - [x] Xor
    - [x] Logical
      - [x] And
      - [x] Or
  - [x] Ternary

**Variables**
  - [x] Locals
  - [x] Globals
  - [x] Shadowing

**Control constructs**
  - [x] Return
  - [x] Break / Continue
    - [ ] With label
  - [x] If
  - [x] While
  - [x] Do-While
  - [x] For
  - [x] Switch
    - [ ] On strings (TBD: hashmap or case extension)
  - [x] Throw
    - [ ] Catch (waiting for exceptions spec 🦄)

**File-level imports and exports**
  - [x] Import/export resolution
  - [x] Re-exports
  - [ ] Wildcard imports

**Module-level imports and exports**
  - [x] Functions
  - [x] Constant globals
  - [x] Namespaced functions and constant globals
  - [ ] Class members

**Classes**
  - [x] Memory layout
  - [x] Constructors
  - [x] Methods
    - [x] Static
    - [x] Instance
    - [ ] Virtual, i.e., abstract
  - [x] Field access
    - [x] Static
    - [x] Instance
  - [x] Getters/setters
    - [x] Static
    - [x] Instance

**Standard library**
  - [x] Built-ins
    - [x] Math
    - [x] Memory access
    - [x] Control flow
    - [x] Host operations
    - [x] Assertions
    - [x] Host imported
  - [ ] Arrays
    - [x] Basics
  - [ ] Strings
    - [x] Basics
  - [ ] Sets
  - [ ] Maps

... and one day ...

- [ ] 🦄 Compile AssemblyScript to WebAssembly