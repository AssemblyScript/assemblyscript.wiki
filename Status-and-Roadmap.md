Current state of development is tracked in [GitHub projects](https://github.com/AssemblyScript/assemblyscript/projects).

High level status
-----------------

* Most of TypeScript's AOT-compatible syntax is supported
* A managed runtime takes care of memory management and GC
* Classes are more like C-structs with methods (no virtual overloads yet)
* Standard library is functional but still needs more work
* Throwing an exception terminates the entire program (needs [WebAssembly/exception-handling](https://github.com/WebAssembly/exception-handling))
* We need more tests (pretty sure this will remain here)

High level goals
----------------

- [x] Get a memory manager and GC combo up and running
  - [x] Memory manager (TLSF)
  - [x] Automatic reference counting & garbage collection (PureRC)
- [x] Get a working standard library up (where AOT-compatible)
- [ ] Improve linking, e.g. with C, based on what's supported by common tools
- [ ] Compile the AssemblyScript compiler to WebAssembly using itself
- [ ] Provide tools to automatically generate glue code and definitions

And, of course, keep up with the state of WebAssembly, most notably at this point:

Proposal | Phase | Status
---------|-------|--------
[Sign Extension Operations](https://github.com/WebAssembly/sign-extension-ops) | standardized | --enable sign-extension
[Mutable Globals](https://github.com/WebAssembly/mutable-global) | standardized | --enable mutable-global
[Non-trapping float-to-int Conversions](https://github.com/WebAssembly/nontrapping-float-to-int-conversions) | standardized | --enable nontrapping-f2i
[Bulk Memory Operations](https://github.com/WebAssembly/bulk-memory-operations) | standardized | --enable bulk-memory
[Reference Types](https://github.com/WebAssembly/reference-types) | standardized | --enable reference-types
[Multi-Value](https://github.com/WebAssembly/multi-value) | standardized |
[SIMD](https://github.com/WebAssembly/simd) | implementation | --enable simd
[Threads](https://github.com/WebAssembly/threads) | implementation | --enable threads
[Tail Call](https://github.com/WebAssembly/tail-call) | implementation |
[Exception Handling](https://github.com/WebAssembly/exception-handling) | implementation |
[Function References](https://github.com/WebAssembly/function-references) | proposal |
[Interface Types](https://github.com/WebAssembly/interface-types) | proposal |
[Memory64](https://github.com/WebAssembly/memory64) | proposal |
[Wasm GC](https://github.com/WebAssembly/gc) | proposal |

Standard library compatibility
------------------------------

AssemblyScript comes with its own lightweight [standard library](https://github.com/AssemblyScript/assemblyscript/tree/master/std/assembly) that aims to be as compatible as it can get to what you'd expect in the browser. The following table outlines what's implemented already:

| Feature            |   | Notes
|--------------------|:-:|-------
||
| <h3><b>Globals</b></h3>
| NaN                | ✓ | Context-sensitive (f32 in f32 context, otherwise f64)
| Infinity           | ✓ | Context-sensitive (f32 in f32 context, otherwise f64)
| isFinite           | ✓
| isNaN              | ✓
| parseFloat         | ✓ |
| parseInt           | ✓
| decodeURI          | ✓
| decodeURIComponent | ✓
| encodeURI          | ✓
| encodeURIComponent | ✓
||
| <h3><b>Number</b></h3> |   | There is no `Number` object in AssemblyScript, but one for [each type](./Types) instead.
| EPSILON            | ✓
| MIN_VALUE          | ✓
| MAX_VALUE          | ✓
| MIN_NORMAL_VALUE   | ✓ | AssemblyScript specific
| MIN_SAFE_INTEGER   | ✓
| MAX_SAFE_INTEGER   | ✓
| NaN                | ✓
| NEGATIVE_INFINITY  | ✓
| POSITIVE_INFINITY  | ✓
| isFinite           | ✓
| isInteger          | ✓
| isNaN              | ✓
| isSafeInteger      | ✓
| parseFloat         | ✓
| parseInt           | ✓
| toExponential      |
| toFixed            |
| toLocaleString     |
| toPrecision        |
| toString           | ✓
||
| <h3><b>Array</b></h3>
| length             | ✓
| at                 | ✓ | Stage 3 Proposal
| from               |
| isArray            | ✓
| of                 |
| concat             | ✓
| copyWithin         | ✓
| entries            |
| every              | ✓ | No closures yet
| fill               | ✓
| filter             | ✓ | No closures yet
| find               |
| findLast           |   | Stage 3 Proposal
| findIndex          | ✓ | No closures yet
| findLastIndex      |   | Stage 3 Proposal
| flat               | ✓ | Partially
| flatMap            |
| forEach            | ✓ | No closures yet
| includes           | ✓
| indexOf            | ✓
| join               | ✓
| keys               |
| lastIndexOf        | ✓
| map                | ✓ | No closures yet
| pop                | ✓
| push               | ✓
| reduce             | ✓ | No closures yet
| reduceRight        | ✓ | No closures yet
| reverse            | ✓
| shift              | ✓
| slice              | ✓
| some               | ✓ | No closures yet
| sort               | ✓
| splice             | ✓ | Partially implement without inserting items 
| toLocaleString     |
| toString           | ✓
| unshift            | ✓
| values             |
| [Symbol.iterator]  |
||
| <h3><b>TypedArray</b></h3>
| BYTES_PER_ELEMENT  | ✓
| at                 | ✓ | Stage 3 Proposal
| buffer             | ✓
| byteLength         | ✓
| byteOffset         | ✓
| length             | ✓
| from               |
| of                 |
| copyWithin         | ✓
| entries            |
| every              | ✓ | No closures yet
| fill               | ✓
| filter             | ✓ | No closures yet
| find               |
| findLast           |   | Stage 3 Proposal
| findIndex          | ✓ | No closures yet
| findLastIndex      |   | Stage 3 Proposal
| forEach            | ✓ | No closures yet
| includes           | ✓
| indexOf            | ✓
| join               | ✓
| keys               |
| lastIndexOf        | ✓
| map                | ✓ | No closures yet
| reduce             | ✓ | No closures yet
| reduceRight        | ✓ | No closures yet
| reverse            | ✓
| set                | ✓
| slice              | ✓
| some               | ✓ | No closures yet
| sort               | ✓
| subarray           | ✓
| toLocaleString     |
| toString           | ✓
| values             |
| [Symbol.iterator]  |
||
| <h3><b>ArrayBuffer</b></h3> | <b>✓</b>
| byteLength         | ✓
| isView             | ✓
| slice              | ✓
| toString           | ✓
||
| <h3><b>DataView</b></h3> | <b>✓</b>
| buffer             | ✓
| byteLength         | ✓
| byteOffset         | ✓
| getInt8            | ✓
| getUint8           | ✓
| getInt16           | ✓
| getUint16          | ✓
| getInt32           | ✓
| getUint32          | ✓
| getInt64           | ✓ | AssemblyScript specific
| getUint64          | ✓ | AssemblyScript specific
| getBigInt64        |   | Required BigInt
| getBigUint64       |   | Required BigInt
| getFloat32         | ✓
| getFloat64         | ✓
| setInt8            | ✓
| setUint8           | ✓
| setInt16           | ✓
| setUint16          | ✓
| setInt32           | ✓
| setUint32          | ✓
| setInt64           | ✓ | AssemblyScript specific
| setUint64          | ✓ | AssemblyScript specific
| setBigInt64        |   | Required BigInt
| setBigUint64       |   | Required BigInt
| setFloat32         | ✓
| setFloat64         | ✓
| toString           | ✓
||
| <h3><b>String</b></h3>
| length             | ✓
| fromCharCode       | ✓
| fromCharCodes      | ✓ | AssemblyScript specific
| fromCodePoint      | ✓
| fromCodePoints     | ✓ | AssemblyScript specific
| UTF8               | ✓ | AssemblyScript specific (See [docs](https://docs.assemblyscript.org/standard-library/string#utf8))
| UTF16              | ✓ | AssemblyScript specific (See [docs](https://docs.assemblyscript.org/standard-library/string#utf16))
| at                 | ✓ | Stage 3 Proposal
| charAt             | ✓
| charCodeAt         | ✓
| concat             | ✓
| endsWith           | ✓
| includes           | ✓
| indexOf            | ✓
| lastIndexOf        | ✓
| localeCompare      | ✓ | Very basic. Without `locales` and `options`
| match              |
| matchAll           |   |
| normalize          |
| padEnd             | ✓
| padStart           | ✓
| repeat             | ✓
| replace            | ✓ | Without Regexp and callback yet
| replaceAll         | ✓
| search             |
| slice              | ✓
| split              | ✓ | Without Regexp
| startsWith         | ✓
| substr             | ✓
| substring          | ✓
| toLocaleLowerCase  |
| toLocaleUpperCase  |
| toLowerCase        | ✓
| toUpperCase        | ✓
| toString           | ✓
| trim               | ✓
| trimLeft/trimStart | ✓
| trimRight/trimEnd  | ✓
| [Symbol.iterator]  |
| raw                |
||
| <h3><b>Symbol</b></h3> | <b>✓</b>
| hasInstance        | ✓
| isConcatSpreadable | ✓
| isRegExp           | ✓
| match              | ✓
| replace            | ✓
| search             | ✓
| species            | ✓
| split              | ✓
| toPrimitive        | ✓
| toStringTag        | ✓
| unscopables        | ✓
| for                | ✓
| keyFor             | ✓
| toString           | ✓
||
| <h3><b>Math</b></h3> | <b>✓</b> | This also applies to specific **Mathf** (single float point) version of **Math**
| E                  | ✓
| LN10               | ✓
| LN2                | ✓
| LOG10E             | ✓
| LOG2E              | ✓
| PI                 | ✓
| SQRT1_2            | ✓
| SQRT2              | ✓
| sincos_sin         | ✓ | AssemblyScript specific
| sincos_cos         | ✓ | AssemblyScript specific
| abs                | ✓
| acos               | ✓
| acosh              | ✓
| asin               | ✓
| asinh              | ✓
| atan               | ✓
| atan2              | ✓
| atanh              | ✓
| cbrt               | ✓
| ceil               | ✓
| clz32              | ✓ | Just for compatibility. Not recommended.
| cos                | ✓
| cosh               | ✓
| exp                | ✓
| exp2               | ✓ | AssemblyScript specific
| expm1              | ✓
| floor              | ✓
| fround             | ✓
| hypot              | ✓
| imul               | ✓ | Just for compatibility. Not recommended.
| log                | ✓
| log10              | ✓
| log1p              | ✓
| log2               | ✓
| max                | ✓
| min                | ✓
| pow                | ✓
| random             | ✓
| seedRandom         | ✓ | AssemblyScript specific
| round              | ✓
| sign               | ✓
| signbit            | ✓ | Stage 1 Proposal
| sin                | ✓
| sincos             | ✓ | AssemblyScript specific
| sinh               | ✓
| sqrt               | ✓
| tan                | ✓
| tanh               | ✓
| trunc              | ✓
||
| <h3><b>Map</b></h3>
| size               | ✓
| clear              | ✓
| delete             | ✓
| entries            |
| forEach            |
| get                | ✓
| has                | ✓
| set                | ✓
| upsert             |   | [Stage 3 proposal](https://docs.google.com/presentation/d/1n6eii2PYw_6ljFdhsYepcqdqt0voh_QzLjU7hFp8ATE/edit#slide=id.g71caf6dd66914472_123)
| keys               | ✓ | Return array instead iterator currently
| values             | ✓ | Return array instead iterator currently
| toString           | ✓
| [Symbol.iterator]  |
||
| <h3><b>Set</b></h3>
| size                | ✓
| add                 | ✓
| clear               | ✓
| delete              | ✓
| difference          |   | Stage 2 Proposal
| entries             |
| forEach             |
| has                 | ✓
| intersection        |   | Stage 2 Proposal
| isDisjointFrom      |   | Stage 2 Proposal
| isSubsetOf          |   | Stage 2 Proposal
| isSupersetOf        |   | Stage 2 Proposal
| union               |   | Stage 2 Proposal
| symmetricDifference |   | Stage 2 Proposal
| values              | ✓ | Return array instead iterator currently
| toString            | ✓
| [Symbol.iterator]   |
||
| <h3><b>WeakMap</b></h3>
| delete             |
| get                |
| has                |
| set                |
| toString           |
||
| <h3><b>WeakSet</b></h3>
| add                |
| delete             |
| has                |
| toString           |
||
| <h3><b>Console</b></h3>
| assert             |
| clear              |
| count              |
| countReset         |
| dir                |
| error              |
| group              |
| groupCollapsed     |
| groupEnd           |
| info               |
| log                |
| table              |
| time               |
| timeEnd            |
| trace              |
| warn               |
||
| <h3><b>JSON</b></h3>
| parse              |
| stringify          |
||
| <h3><b>Object</b></h3>
| is                   | ✓
| keys                 |
| assign               |
| create               |
| entries              |
| getOwnPropertyNames  |
| getOwnPropertySymbols|
| toString             |
| values               |
||
| <h3><b>Date</b></h3>
| UTC                | ✓
| now                | ✓
| parse              | ✓ | Only for ISO format
| getDate            |
| getDay             |
| getFullYear        |
| getHours           |
| getMilliseconds    |
| getMinutes         |
| getMonth           |
| getSeconds         |
| getTime            | ✓
| getTimezoneOffset  |
| getUTCDate         | ✓
| getUTCDay          | ✓
| getUTCFullYear     | ✓
| getUTCHours        | ✓
| getUTCMilliseconds | ✓
| getUTCMinutes      | ✓
| getUTCMonth        | ✓
| getUTCSeconds      | ✓
| setDate            |
| setFullYear        |
| setHours           |
| setMilliseconds    |
| setMinutes         |
| setMonth           |
| setSeconds         |
| setTime            | ✓
| setUTCDate         | ✓
| setUTCFullYear     | ✓
| setUTCHours        | ✓
| setUTCMilliseconds | ✓
| setUTCMinutes      | ✓
| setUTCMonth        | ✓
| setUTCSeconds      | ✓
| toDateString       | ✓
| toISOString        | ✓
| toJSON             |
| toLocaleDateString |
| toLocaleString     |
| toLocaleTimeString |
| toString           | ✓ | Without timezone and local offset
| toTimeString       | ✓ | Without timezone and local offset
| toUTCString        | ✓
||
| <h3><b>Error</b></h3>
| message            | ✓
| name               | ✓
| stack              |
| toString           | ✓
||
| <h3><b>Iterator / AsyncIterator</b></h3>
| asIndexedPairs     |   | [Iterator helpers proposal (Stage 2)](https://github.com/tc39/proposal-iterator-helpers)
| drop               |   | Iterator helpers proposal (Stage 2)
| every              |   | Iterator helpers proposal (Stage 2)
| from               |   | Iterator helpers proposal (Stage 2)
| filter             |   | Iterator helpers proposal (Stage 2)
| find               |   | Iterator helpers proposal (Stage 2)
| flatMap            |   | Iterator helpers proposal (Stage 2)
| forEach            |   | Iterator helpers proposal (Stage 2)
| map                |   | Iterator helpers proposal (Stage 2)
| next               |
| reduce             |   | Iterator helpers proposal (Stage 2)
| return             |
| take               |   | Iterator helpers proposal (Stage 2)
| throw              |
| toArray            |   | Iterator helpers proposal (Stage 2)
| some               |   | Iterator helpers proposal (Stage 2)
||
| <h3><b>Promise</b></h3>
| all                |
| allSettled         |
| any                |   | [Stage 2](https://github.com/tc39/proposal-promise-any)
| race               |
| reject             |
| resolve            |
| catch              |
| finally            |
| then               |
||
| <h3><b>RegExp</b></h3>
| lastIndex          |
| dotAll             |
| flags              |
| global             |
| ignoreCase         |
| multiline          |
| source             |
| sticky             |
| unicode            |
| exec               |
| test               |
| toString           |
| [Symbol.replace]   |
| [Symbol.search]    |
| [Symbol.split]     |
||
| <h3><b>Atomics</b></h3> | <b>✓</b>
| add                | ✓
| and                | ✓
| compareExchange    | ✓
| exchange           | ✓
| fence              | ✓
| isLockFree         | ✓
| load               | ✓
| notify             | ✓
| or                 | ✓
| store              | ✓
| sub                | ✓
| wait               | ✓
| wake               | ✓
| xor                | ✓
||
| <h3><b>SIMD (v128)</b></h3> | <b>✓</b>
| const              | ✓
| splat              | ✓
| extract_lane(_u/_s)| ✓
| replace_lane       | ✓
| shuffle            | ✓
| swizzle            | ✓
| add                | ✓
| sub                | ✓
| mul                | ✓
| neg                | ✓
| add_sat_(u/s)      | ✓
| sub_sat_(u/s)      | ✓
| shl                | ✓
| shr_(u/s)          | ✓
| and                | ✓
| or                 | ✓
| xor                | ✓
| not                | ✓
| andnot             | ✓
| bitselect          | ✓
| any_true           | ✓ |
| all_true           | ✓ |
| bitmask            | ✓ | Only i8x16/i16x8/i32x4
| eq                 | ✓
| ne                 | ✓
| lt(_u/_s)          | ✓
| le(_u/_s)          | ✓
| gt(_u/_s)          | ✓
| ge(_u/_s)          | ✓
| load               | ✓
| load_lane          | ✓ | **New**
| load_splat         | ✓
| load_zero          | ✓ | **New**
| load8x8_(u/s)      | ✓
| load16x4_(u/s)     | ✓
| load32x2_(u/s)     | ✓
| store              | ✓
| store_lane         | ✓ | **New**
| abs                | ✓
| min_(s/u)          | ✓ | except i64x2
| max_(s/u)          | ✓ | except i64x2
| min                | ✓ | Only f32x4/f64x2
| max                | ✓ | Only f32x4/f64x2
| pmin               | ✓ | Only f32x4/f64x2
| pmax               | ✓ | Only f32x4/f64x2
| ceil               | ✓ | Only f32x4/f64x2
| floor              | ✓ | Only f32x4/f64x2
| trunc              | ✓ | Only f32x4/f64x2
| nearest            | ✓ | Only f32x4/f64x2
| dot                | ✓ | Only i16x8
| avgr_u             | ✓ | Only i8x16/i16x8
| div                | ✓ | Only f32x4/f64x2
| sqrt               | ✓ | Only f32x4/f64x2
| convert_(u/s)      | ✓
| convert_low        | ✓ | **New**
| trunc_sat_(s/u)    | ✓
| trunc_sat_(s/u)_zero | ✓
| narrow_(u/s)       | ✓
| extend_low         | ✓
| extend_high        | ✓
| extadd_pairwise_(u/s) | ✓ | Only i8x16/i16x8 **New** 
| extmul_low_(u/s)   | ✓ | **New** 
| extmul_high_(u/s)  | ✓ | **New** 
| demote_zero        | ✓ | Only f64x2 **New** 
| promote_low        | ✓ | Only f32x4 **New** 
| q15mulr_sat        | ✓ | Only i16x8 **New**
||
| <h3><b>BigInt</b></h3>
| `BigInt(str)`          |
| `BigInt(num)`          |
| `i32(bn)`, `u32(bn)`   |
| `i64(bn)`, `u64(bn)`   |
| `f64(bn)`, `f32(bn)`   |
| asIntN                 |
| asUintN                |
| `!a`                   |
| `-a`                   |
| `~a`                   |
| `a++`                  |
| `a--`                  |
| `a & b`                |
| `a \| b`               |
| `a ^ b`                |
| `a + b`                |
| `a - b`                |
| `a * b`                |
| `a / b`                |
| `a % b`                |
| `a ** b`               |
| `a << b`               |
| `a >> b`               |
| `a >>> b`              |
| `a == b`               |
| `a != b`               |
| `a > b`                |
| `a < b`                |
| `a >= b`               |
| `a <= b`               |
| toLocaleString         |
| toString               |
  