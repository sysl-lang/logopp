# Logo++

*Classic Logo. Modern capabilities.*

## Vision

Logo++ is a modern, general-purpose dialect of Logo that preserves its syntactic simplicity, educational philosophy and interactive nature while introducing contemporary programming capabilities.

The objective is to extend Logo, not reinvent it.

## Design principles

- Backward compatibility wherever practical.
- Minimal syntax and punctuation.
- Code as data and metaprogramming.
- Interactive and exploratory programming.
- Accessibility to beginners without limiting experienced programmers.
- Consistent evaluation rules.

## Language features

### Traditional Logo

Preserve procedures, words, lists, recursion, turtle graphics and traditional variable manipulation.

```logo
to square :size
  repeat 4 [
    forward :size
    right 90
  ]
end

square 100
```

### Mutable and immutable bindings

Introduce `val` and `var` while retaining `make`.

```logo
val "size 100
var "count 0

make "count :count + 1
```

### Strings

Introduce conventional strings alongside traditional Logo words.

```logo
val "message "Hello, world!"
print :message
```

### First-class closures

Extend square-bracket syntax with an arrow to introduce lexically scoped anonymous functions.

```logo
val "factor 10
val "scale [x -> :x * :factor]
```

### Code as data

Preserve the traditional semantics of quoted instruction lists.

```logo
val "instructions [forward 100 right 90]
run :instructions
```

### Objects

Introduce prototype-based objects supporting properties, methods, inheritance and dynamic message passing.

Dot notation provides convenient property access and method invocation.

```logo
val "t1 new turtle
val "t2 new turtle

t1.forward 100
t2.right 90
t2.forward 50

print :t1.x
```

Objects can also define their own properties and methods.

```logo
val "person object [
  name "Alice"
  age 25
  greet [-> print sentence "Hello" :self.name]
]

person.greet
```

Dynamic message passing remains available through the `send` primitive.

```logo
send :t1 "forward 100
send :t2 "right 90
```

### Additional capabilities

- Dictionaries and modern collection operations.
- Modules and imports.
- Structured error handling.
- Events and animation.
- Multiple independent turtles.
- Interactive graphics.

## Implementation

Logo++ will be implemented in Sysl, targeting both native desktop platforms and WebAssembly through LLVM.

The interpreter will remain independent of its graphical frontend, enabling:

- Native desktop applications.
- Command-line execution and an interactive REPL.
- Browser-based programming.
- Embedding in other applications.

Logo++ will also serve as a substantial real-world project for establishing and validating Sysl's WebAssembly support.

## Development environment

The browser-based environment should provide:

- Source editing and syntax highlighting.
- Interactive REPL.
- Turtle graphics.
- Debugging and variable inspection.
- Shareable programs and projects.

## Outstanding design decisions

- Compatibility between traditional quoted words and modern strings.
- Integration of lexical closures with traditional dynamic scoping.
- Closure invocation and parameter syntax.
- Object construction and method invocation semantics.
- Selection of a reference Logo dialect for compatibility.

## Philosophy

Logo++ should have a low floor and a high ceiling. A child should be able to draw a square within minutes, while an experienced programmer should be able to develop sophisticated applications without outgrowing the language.

Simplicity should never imply a lack of expressive power.
