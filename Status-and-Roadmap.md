Current state of development is tracked in [GitHub projects](https://github.com/AssemblyScript/assemblyscript/projects).

High level status
-----------------

* Most of TypeScript's AOT-compatible syntax is supported
* Manual memory management is in but GC remains to do
* Classes are still wonky when it comes to the details
* Standard library is very basic and needs a lot of work
* No exception support yet, waiting for [WebAssembly/exception-handling](https://github.com/WebAssembly/exception-handling) to land
* We need more tests (pretty sure this will remain here)

High level goals
----------------

- [ ] Get a memory manager and GC combo up and running
  - [x] Memory manager
  - [ ] GC
- [ ] Get a standard library up that "just works" (where AOT-compatible)
- [ ] Improve linking, e.g. with C, based on what's supported by common tools
- [ ] Compile the AssemblyScript compiler to WebAssembly using itself
- [ ] Provide tools to automatically generate glue code and definitions

And, of course, keep up with the state of WebAssembly, most notably at this point:

Proposal | Phase | Status
---------|-------|--------
[Sign Extension Operations](https://github.com/WebAssembly/sign-extension-ops) | implementation | --feature sign-extension
[Mutable Globals](https://github.com/WebAssembly/mutable-global) | implementation | --feature mutable-global
[Non-trapping float-to-int Conversions](https://github.com/WebAssembly/nontrapping-float-to-int-conversions) | implementation |
[Reference Types](https://github.com/WebAssembly/reference-types) | implementation |
[Multi-value](https://github.com/WebAssembly/multi-value) | implementation |
[Bulk Memory Operations](https://github.com/WebAssembly/bulk-memory-operations) | implementation |
[Exception handling](https://github.com/WebAssembly/exception-handling) | proposal |
[Host Bindings](https://github.com/WebAssembly/host-bindings) | proposal |
[Threads](https://github.com/WebAssembly/threads) | proposal |
[GC](https://github.com/WebAssembly/gc) | proposal |

Standard library compatibility
------------------------------

### Globals

- [x] NaN
- [x] Infinity
- [x] isFinite()
- [ ] isInteger()
- [x] isNaN()
- [ ] isSafeInteger()
- [ ] parseFloat() <sup>2</sup>
- [x] parseInt()
- [ ] decodeURI()
- [ ] decodeURIComponent()
- [ ] encodeURI()
- [ ] encodeURIComponent()

### Number

Note: There is no `Number` object in AssemblyScript, but one for [each type](./Types) instead.

- [x] EPSILON
- [x] MIN_VALUE
- [x] MAX_VALUE
- [x] MIN_SAFE_INTEGER
- [x] MAX_SAFE_INTEGER
- [x] NaN
- [x] NEGATIVE_INFINITY
- [x] POSITIVE_INFINITY
- [ ] #toExponential()
- [ ] #toFixed()
- [ ] #toLocaleString()
- [ ] #toPrecision()
- [ ] #toString()

### Array

- [x] #length
- [ ] from()
- [ ] isArray()
- [ ] of()
- [x] #concat()
- [ ] #copyWithin()
- [ ] #entries()
- [x] #every()
- [x] #fill()
- [x] #filter()
- [ ] #find()
- [x] #findIndex()
- [ ] #flat()
- [ ] #flatMap()
- [x] #forEach()
- [x] #includes()
- [x] #indexOf()
- [x] #join()
- [ ] #keys()
- [x] #lastIndexOf()
- [x] #map()
- [x] #pop()
- [x] #push()
- [x] #reduce()
- [x] #reduceRight()
- [x] #reverse()
- [x] #shift()
- [x] #slice()
- [x] #some()
- [x] #sort()
- [x] #splice()
- [ ] #toLocaleString()
- [x] #toString()
- [x] #unshift()
- [ ] #values()
- [ ] #`[Symbol.iterator]`()

### TypedArray

- [x] BYTES_PER_ELEMENT
- [x] #buffer
- [x] #byteLength
- [x] #byteOffset
- [x] #length
- [ ] from()
- [ ] of()
- [ ] #copyWithin()
- [ ] #entries()
- [ ] #every()
- [x] #fill()
- [ ] #filter()
- [ ] #find()
- [ ] #findIndex()
- [ ] #forEach()
- [ ] #includes()
- [ ] #indexOf()
- [ ] #join()
- [ ] #keys()
- [ ] #lastIndexOf()
- [ ] #map()
- [ ] #reduce()
- [ ] #reduceRight()
- [ ] #reverse()
- [ ] #set()
- [ ] #slice()
- [ ] #some()
- [x] #sort()
- [x] #subarray()
- [ ] #toLocaleString()
- [ ] #toString()
- [ ] #values()
- [ ] #`[Symbol.iterator]`()

### ArrayBuffer

- [x] #byteLength
- [ ] isView()
- [x] #slice()
- [ ] #transfer()
- [ ] #toString()

### DataView

- [ ] #buffer
- [ ] #byteLength
- [ ] #byteOffset
- [ ] #getInt8()
- [ ] #getUint8()
- [ ] #getInt16()
- [ ] #getUint16()
- [ ] #getInt32()
- [ ] #getUint32()
- [ ] #getInt64() <sup>1</sup>
- [ ] #getUint64() <sup>1</sup>
- [ ] #getFloat32()
- [ ] #getFloat64()
- [ ] #setInt8()
- [ ] #setUint8()
- [ ] #setInt16()
- [ ] #setUint16()
- [ ] #setInt32()
- [ ] #setUint32()
- [ ] #setInt64() <sup>1</sup>
- [ ] #setUint64() <sup>1</sup>
- [ ] #setFloat32()
- [ ] #setFloat64()
- [ ] #toString()

### String

- [x] #length
- [x] fromCharCode()
- [x] fromCharCodes() <sup>1</sup>
- [x] fromCodePoint()
- [x] fromCodePoints() <sup>1</sup>
- [x] #charAt()
- [x] #charCodeAt()
- [x] #concat()
- [x] #endsWith()
- [x] #includes()
- [x] #indexOf()
- [x] #lastIndexOf()
- [ ] #localeCompare()
- [ ] #match()
- [ ] #normalize()
- [x] #padEnd()
- [x] #padStart()
- [x] #repeat()
- [ ] #replace()
- [ ] #search()
- [ ] #slice()
- [x] #split()
- [x] #startsWith()
- [x] #substr()
- [x] #substring()
- [ ] #toLocaleLowerCase()
- [ ] #toLocaleUpperCase()
- [ ] #toLowerCase()
- [ ] #toUpperCase()
- [x] #toString()
- [x] #trim()
- [x] #trimLeft()/#trimStart()
- [x] #trimRight()/#trimEnd()
- [ ] #`[Symbol.iterator]`()
- [ ] raw()

### Symbol

- [x] #for()
- [x] #keyFor()

### Math/Mathf

- [x] E
- [x] LN10
- [x] LN2
- [x] LOG10E
- [x] LOG2E
- [x] PI
- [x] SQRT1_2
- [x] SQRT2
- [x] abs()
- [x] acos()
- [x] acosh()
- [x] asin()
- [x] asinh()
- [x] atan()
- [x] atan2()
- [x] atanh()
- [x] cbrt()
- [x] ceil()
- [x] clz32()
- [ ] cos()
- [x] cosh()
- [x] exp()
- [x] expm1()
- [x] floor()
- [x] fround()
- [x] hypot()
- [x] imul()
- [x] log()
- [x] log10()
- [x] log1p()
- [x] log2()
- [x] max()
- [x] min()
- [x] pow()
- [x] random()
- [x] round()
- [x] sign()
- [ ] sin()
- [x] sinh()
- [x] sqrt()
- [ ] tan()
- [x] tanh()
- [x] trunc()

### Map

- [x] #size
- [x] #clear()
- [x] #delete()
- [ ] #entries()
- [ ] #forEach()
- [x] #get()
- [x] #has()
- [x] #set()
- [ ] #keys()
- [ ] #values()
- [ ] #toString()
- [ ] #`[Symbol.iterator]`()

### Set

- [x] #size
- [x] #add()
- [x] #clear()
- [x] #delete()
- [ ] #entries()
- [ ] #forEach()
- [x] #has()
- [ ] #values()
- [ ] #toString()
- [ ] #`[Symbol.iterator]`()

### WeakMap

- [ ] #delete()
- [ ] #get()
- [ ] #has()
- [ ] #set()
- [ ] #toString()

### WeakSet

- [ ] #add()
- [ ] #delete()
- [ ] #has()
- [ ] #toString()

### console

- [ ] assert()
- [ ] clear()
- [ ] count()
- [ ] dir()
- [ ] error()
- [ ] group()
- [ ] groupCollapsed()
- [ ] groupEnd()
- [ ] info()
- [ ] log()
- [ ] table()
- [ ] time()
- [ ] timeEnd()
- [ ] trace()
- [ ] warn()

### JSON
- [ ] parse()
- [ ] stringify()

### Object

- [ ] is()
- [ ] keys()
- [ ] assign()
- [ ] create()
- [ ] entries()
- [ ] getOwnPropertyNames()
- [ ] getOwnPropertySymbols()
- [ ] #toString()

### Date

- [ ] UTC
- [ ] now()
- [ ] parse()
- [ ] #getDate()
- [ ] #getDay()
- [ ] #getFullYear()
- [ ] #getHours()
- [ ] #getMilliseconds()
- [ ] #getMinutes()
- [ ] #getMonth()
- [ ] #getSeconds()
- [ ] #getTime()
- [ ] #getTimezoneOffset()
- [ ] #getUTCDate()
- [ ] #getUTCDay()
- [ ] #getUTCFullYear()
- [ ] #getUTCHours()
- [ ] #getUTCMilliseconds()
- [ ] #getUTCMinutes()
- [ ] #getUTCMonth()
- [ ] #getUTCSeconds()
- [ ] #setDate()
- [ ] #setFullYear()
- [ ] #setHours()
- [ ] #setMilliseconds()
- [ ] #setMinutes()
- [ ] #setMonth()
- [ ] #setSeconds()
- [ ] #setTime()
- [ ] #setUTCDate()
- [ ] #setUTCFullYear()
- [ ] #setUTCHours()
- [ ] #setUTCMilliseconds()
- [ ] #setUTCMinutes()
- [ ] #setUTCMonth()
- [ ] #setUTCSeconds()
- [ ] #toDateString()
- [ ] #toISOString()
- [ ] #toJSON()
- [ ] #toLocaleDateString()
- [ ] #toLocaleString()
- [ ] #toLocaleTimeString()
- [ ] #toString()
- [ ] #toTimeString()
- [ ] #toUTCString()

### Error/RangeError/TypeError

- [x] #message
- [ ] #stack
- [ ] #toString()

### Promise

- [ ] all()
- [ ] race()
- [ ] reject()
- [ ] resolve()
- [ ] #catch()
- [ ] #finally()
- [ ] #then()

### RegExp

- [ ] $1-$9
- [ ] input ($_)
- [ ] lastMatch ($&)
- [ ] lastParen ($+)
- [ ] lastIndex
- [ ] leftContext ($`)
- [ ] rightContext ($')
- [ ] #flags
- [ ] #global
- [ ] #ignoreCase
- [ ] #multiline
- [ ] #source
- [ ] #sticky
- [ ] #unicode
- [ ] #exec()
- [ ] #test()
- [ ] #toSource()
- [ ] #toString()
- [ ] #`[Symbol.replace]`()
- [ ] #`[Symbol.search]`()
- [ ] #`[Symbol.split]`()

### BigInt

<sup>1</sup> AssemblyScript-specific<br />
<sup>2</sup> Filler implementation present