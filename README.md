# Logo++

*Classic Logo. Modern capabilities.*

Logo++ is a modern, general-purpose dialect of Logo. It keeps Logo's simple syntax, its educational
philosophy and its interactive feel, and adds closures, strings, prototype objects, dictionaries,
modules, structured errors and multiple turtles. It aims to extend Logo, not reinvent it.

The interpreter is written in [sysl](https://github.com/sysl-lang/sysl) and does not depend on any
graphical frontend. It is meant to run as a command-line REPL, inside desktop applications, embedded
in other programs, and in the browser through WebAssembly.

```logo
to square :size
  repeat 4 [
    forward :size
    right 90
  ]
end

square 100
```

**Status:** design. The full vision is in [docs/vision.md](docs/vision.md).
