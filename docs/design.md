# Logo++ — design proposal

This document answers the five open questions in [`vision.md`](vision.md), states the evaluation
rules exactly, and lays out the interpreter: its architecture in sysl, what the browser build needs
from sysl, and a staged plan. The vision is binding. **Logo++ extends Logo and does not reinvent
it**, so every choice below starts from what a reference dialect already does and changes as
little as it can.

Citations:

- **[UCB]**: *Berkeley Logo 6.2 User Manual*, <https://people.eecs.berkeley.edu/~bh/docs/html/usermanual.html>,
  cited by section name. Sections also present in the 5.x text manual
  (<https://people.eecs.berkeley.edu/~bh/usermanual>) are marked [UCB5].
- **[FMS]**: the FMSLogo manual, <https://fmslogo.sourceforge.io/manual/>, cited by page.
- **[CSLS]**: Brian Harvey, *Computer Science Logo Style*, 2nd ed., MIT Press 1997. Volume 2 has
  the "Dynamic Scope" section and volume 3, chapter 4 ("Programming Language Design") discusses
  lexical against dynamic scope (<https://people.eecs.berkeley.edu/~bh/v3-toc2.html>).
- **[HOPL]**: Solomon, Harvey, Kahn, Lieberman, Miller, Minsky, Papert, Silverman, "History of
  Logo", *Proc. ACM Program. Lang.* 4, HOPL (2020), which has subsections titled "Arguments for
  Dynamic Scope" and "Arguments for Lexical Scope".
- **[Scala]**: the user's earlier interpreter, `~/dev/logo/shared/src/main/scala/io/github/edadma/logo/`.
- **[Ogol]**: `sysl-lang/ogol` 0.3.5.

UCBLogo and FMSLogo are GPL. Logo++ is written **from their manuals, never from their source**,
and its conformance tests are written from the manuals too. No GPL test file is fetched, even at
test time.

---

## 0. What exists to build on

### The Scala interpreter [Scala]

It has about 3,100 lines of main sources and twenty test suites, `UCBLogoTests` among them.

- **Reading.** `tokenize.scala` turns text into a flat `Seq[LogoValue]` of words. Brackets and
  parentheses are tokens of their own, and operators split words *outside* brackets but not inside
  them. A minus sign is unary when whitespace comes before it and a digit after it.
- **Evaluation** works straight off that token stream. Nothing is pre-parsed: `evalCPS` descends
  comparison, then additive, multiplicative, power and primary. A primary that names a procedure
  consumes that procedure's arity's worth of `evalCPS` arguments, which is UCBLogo's precedence
  ([UCB5] "NUMERIC OPERATIONS", MINUS: "MINUS 3 + 4 means -(3+4)").
- **Control.** It is written in continuation-passing style with a trampoline (`More`, `Done`,
  `PendingCall`, and one `Pending…` marker for each control form). That gives tail calls
  (`TCOTests`) and, through `shouldYield`/`markYield`, lets a frontend take control back between
  steps for animation.
- **Scope** is dynamic by shallow binding: a frame records saved values, and `local` or
  `localmake` restores them on exit.
- **Templates** (`?`, a procedure-name word) are run by **substituting text and re-running the
  interpreter on a string**. That loses identity and position and is slow.
- **Builtins.** About 180 of them in `Procedure.scala`, with French aliases (`avance`, `droite`, …),
  a numeric tower up to quaternions through `dal`, and optional and rest parameters (`(proc a b c)`).
- **Drawing** is a `Seq[Draw]` display list that the frontend reads. The core keeps no pixels.

What carries over: the **display list**, **step-wise evaluation that can yield**, the **UCBLogo test
corpus as behaviour to match** (it is the user's own work and not GPL), and **optional and rest
parameters**. What does not: text substitution for templates, and re-tokenizing strings.

### Ogol [Ogol]

Ogol is a Logo-shaped language for a microcontroller, and it **departs from Logo on purpose** in the
very places Logo++ must not:

| | Ogol | Logo++ |
|---|---|---|
| sigils | none (`set x 5`, `x`) | `"x`, `:x`, `make` kept |
| scope | lexical (procedure sees params and globals) | dynamic for `to`, lexical for closures (§1.2) |
| line | a hard boundary | an instruction may span lines, as in Logo |
| datum | Num, Word, Bool are three kinds | the word is the datum; `"12` is a number |
| parse | whole line to a tree, ahead of time | per instruction, at run time (§2) |
| `count` | absent | present |

What Logo++ **reuses**: Ogol's *reader architecture*, which is already the org's `sh.sysl.parsing`
(byte cursor, spans, line table, diagnostics that quote the line and put a caret under it). It also
reuses three of Ogol's ideas: a `More` fault that tells *unfinished* from *wrong*, so a console can
ask for a continuation line; diagnostics written through the transcript; and the rule that a
definition's name is entered before its body is read. **No Ogol code is reused.** Its `Value`,
`Expr` and evaluator encode exactly the departures above.

### Org packages

| package | used for |
|---|---|
| `parsing` | cursor, spans, line table, literal escapes, diagnostics. Any *generic* reading machinery Logo++ needs and `parsing` lacks goes into `parsing` first, released, then consumed |
| `repl` | the native REPL: a pure-sysl line editor with history, completion closures and **continuation lines** (needed for `to … end`). It is preferred over `linenoise`, which is a C binding and has no continuation hook |
| `png` | a pure-sysl PNG writer, for a rasterising frontend with no C |
| `cairo` | the desktop renderer, and PNG, SVG and PDF export from one drawing path |
| `sdl3` / `syslui-sdl` | the desktop window, the frame loop and events |

---

## 1. The five outstanding design decisions

### 1.1 Traditional quoted words and modern strings

The vision writes `val "message "Hello, world!"`. **In every reference dialect that is not a
string.** "After a quotation mark outside square brackets, a word is delimited by a space, a square
bracket, or a parenthesis" ([UCB5] "TOKENIZATION"), so UCBLogo reads `"Hello,` as one word and then
`world!"` as a call of an undefined procedure. Its only spelling for a word with a space is vertical
bars: "All characters between vertical bars are treated as if they were letters", and they are
"forever special, even if the word or list containing them is later reparsed" ([UCB] "TOKENIZATION").

**Option A — a closing quote makes a string, and a string *is* a word.** No new type. A `"` token
that the rule below closes reads as a word whose characters are all letters, exactly as `|…|`
would.

```logo
val "message "Hello, world!"     ; one word: Hello, world!
print :message                    ; Hello, world!
print "yes" = "yes                ; true. It is the same word
print count "Hello, world!"       ; 13
print first "Hello, world!"       ; H
```

**The closing rule.** It must keep `make "result "`, the classic empty word at the end of a line.
Reading from a `"` outside brackets, find the next `"` *on the same line*. It closes a string
**iff** (1) the character before it is not whitespace, **and** (2) the character after it is a
delimiter: whitespace, `]`, `)`, `;` or the end of the line. Otherwise the opening `"` is a classic
quote. `\"` puts a quote inside a string, as `\` already escapes a character in a UCBLogo word.

| text | reads as | classic reading |
|---|---|---|
| `"Hello, world!"` | word `Hello, world!` | `Hello,` then call `world!"` (error) |
| `make "result "` | `"result`, then the empty word | same |
| `make "x "hi` | `"x`, `"hi` | same |
| `print "hi"` | word `hi` | word `hi"` (**differs**) |
| `print "a "b"` | `"a`, then string `b` | `a`, then word `b"` (**differs**) |
| `print "x" "y"` | strings `x`, `y` | words `x"`, `y"` (**differs**) |
| `print "say \"hi\" now"` | `say "hi" now` | (garbage) |

The only incompatibility is a word that *ends* in a quote mark. That is a typo in every real program
I know of, and Logo++ warns on it in compatibility mode (§1.5).

**Inside brackets** a string is one element, so `[print "Hello, world!"]` is a two-element list.
Its second element is the word `"Hello, world!"`, *including* its quote, so that `run` evaluates it
to `Hello, world!`, just as `[print "x]` holds the word `"x`. Its space is marked as a letter in the
same way vertical bars mark one, so a later `run` or `runparse` does not split it.

**Option B — a distinct delimiter, `'Hello, world!'`.** This is unambiguous and has no closing rule.
But it is not what the vision writes, and it takes `'` from words like `don't` when one begins a
token.

**Option C — a separate `string` type** with its own literal, distinct from words (`"yes" = "yes`
is false). It is "conventional" but splits Logo's one datum into two. Every word primitive
(`first`, `butfirst`, `count`, `word`, `member?`) would need a string twin or a conversion, against
"minimal syntax" and "consistent evaluation rules".

**RECOMMENDATION: A.** Strings are words, and `"…"` is a second spelling of UCBLogo's `"|…|`. Logo
already treats a word as a sequence of characters, so a string needs nothing new: every word
primitive already works on it, and `"yes" = "yes` is true, which a beginner expects. The
compatibility cost is one rare typo, and it gets a warning.

### 1.2 Lexical closures and traditional dynamic scoping

"Logo variables follow dynamic scope rules; a variable that is local to a procedure is available to
any subprocedure invoked by that procedure" ([UCB5] "VARIABLE DEFINITION", LOCAL). CSLS teaches
programs that depend on it (vol. 2, "Dynamic Scope"). The vision wants `[x -> :x * :factor]` to be
*lexically* scoped.

```logo
to make.scaler :factor
  output [x -> :x * :factor]
end
val "triple make.scaler 3
print invoke :triple 5            ; 15 needs lexical capture: :factor is gone by now
```

**Option A — everything dynamic.** A closure captures nothing, and `:factor` is looked up when the
closure is *called*. The example fails with "factor has no value". That contradicts the vision.

**Option B — two kinds of frame, one lookup.**

- A `to` procedure keeps dynamic scope exactly.
- A closure captures the frame it was written in, and a variable read inside it looks
  **lexically first, then dynamically, then globally**.
- Every frame has two links: `lexical` (for a `to` procedure, the global frame; for a closure
  activation, the captured frame) and `caller`. `:x` walks the `lexical` chain *up to but not
  including* the global frame, then the `caller` chain, then the globals.
- For a `to` procedure the lexical chain is empty, so its lookup is UCBLogo's, unchanged. No
  existing program can see the difference, because no existing program has a closure.
- `make "x v` assigns the innermost existing binding found by the same walk, or else creates a
  global, which is UCBLogo's rule for `make`. `local`, `localmake`, `val` and `var` bind in the
  *current* frame. `make` on a `val` binding is an error: "x is a val and cannot be changed".

```logo
to outer
  localmake "n 1
  inner
end
to inner
  print :n                         ; 1: dynamic, as in UCBLogo
end

to counter
  var "n 0
  output [-> make "n :n + 1  output :n]
end
val "c counter
print invoke :c                     ; 1
print invoke :c                     ; 2: the captured frame lives on
```

**Option C — lexical everywhere**, as Ogol and Scheme do, with dynamic scope behind a compatibility
switch. This is cleaner for large programs, but it breaks the CSLS idiom of a helper reading its
caller's locals. The switch would split the language in two.

**RECOMMENDATION: B.** It is the only option that keeps every UCBLogo program meaning what it meant
and still gives the vision's closures. [HOPL] records that both scopes have serious arguments in
Logo's own history. B keeps the one Logo users have and adds the other where the new syntax asks
for it.

**The rules a reader has to know:**

1. **A free variable that is not lexically bound is resolved dynamically at the call**, from the
   closure's *caller*, not from where it was written.
2. **UCBLogo's named-slot template `[[x] :x * 2]` is unchanged**: it is a dynamic, non-capturing
   template ([UCB] "TEMPLATE-BASED ITERATION"). Only `->` makes a closure.

### 1.3 Closure invocation and parameter syntax

**Parameters** sit before `->`. They are bare names, because they are names being *bound*, as in
`make "x`'s position and not as in `:x`'s. They follow `to`'s conventions for optional and rest
parameters, written with the same brackets UCBLogo's title line uses:

```logo
[x -> :x * 2]                  ; one input
[x y -> :x + :y]               ; two
[-> print "hi]                 ; none, a thunk
[x [y 1] -> :x * :y]           ; y is optional, default 1
[x [rest] -> fput :x :rest]    ; rest input
```

**Invocation options:**

**Option A — through primitives only.** `invoke :f 5`, `(invoke :f 1 2)`, `apply :f [1 2]`, `map
:f [1 2 3]`. These are UCBLogo's names for running a template, and in Logo++ they accept a closure
as well as a template.

**Option B — A, plus calling a closure by name.** A name that is not a procedure but is bound to a
closure is called like a procedure with the closure's arity. `:name` is still the value and never
calls.

```logo
val "scale [x -> :x * 10]
print scale 5                ; 50, a call
print :scale                 ; [x -> :x * 10], the value
print map :scale [1 2 3]     ; [10 20 30]
(scale 5)                    ; optional and rest inputs need parentheses, as for any procedure
```

**Option C — B, plus juxtaposition of a value: `(:f 5)`.** In UCBLogo that is an error ("you don't
say what to do with 5"), so it is free syntax. But `(:f)` then means *call* when `:f` is a closure
and *value* otherwise, which is exactly the inconsistency the colon exists to prevent.

**RECOMMENDATION: B.** It gives one uniform rule for the whole language: **a bare name invokes and a
coloned name reads.** The same rule decides §1.4's `t1.forward 100` against `:t1.x`. A procedure
defined with `to` beats a closure-valued variable of the same name. Logo keeps procedures and
variables in separate namespaces, and that stays true. The fallback applies only when no procedure
has the name, and §2.4 says when its arity is fixed.

### 1.4 Object construction and method invocation

UCBLogo 6 already has prototype objects: "we use prototyping OOP, in which any object (instance)
can serve as the model, the prototype" ([UCB] "OBJECTS"). It has `SOMETHING`, `KINDOF`, `ONEOF`,
`HAVE` and `HAVEMAKE` (object variables), `SELF`, `MYNAMES`, `ASK` ("Temporarily sets the current
object to object while running the instructions or expression in runlist"), `TALKTO`, and the dotted
`usual.foo`, which reaches the parent's version of `foo`. In UCBLogo, a method runs with the object
as the **current object**, and the object's variables are visible as ordinary variables.

**Option A — UCBLogo's model, with dot notation as sugar for `ask`.** `t1.forward 100` is `ask :t1
[forward 100]`, and properties are object variables. This is fully compatible, but there is no
object literal, and `:t1.x` needs `ask :t1 [:x]`.

**Option B — slot objects, as in JavaScript or Self.** An object is a table of slots and a parent
list. `obj.m args` looks `m` up along the chain and calls it with `self` bound. Properties are read
as `:obj.p`. This is what the vision's examples show, but it is a second object system beside
UCBLogo 6's.

**Option C — B's model as the core, with UCBLogo 6's vocabulary defined on it.** One object model:

- **An object** is a mutable table of slots (name → value) and an ordered list of parents. A slot
  lookup searches the object's own slots, then each parent depth-first in order, which is UCBLogo's
  multiple parents (`KINDOF object1 object2`).
- **A method** is a slot holding a closure. **Calling** one binds `self` lexically in the
  activation *and* makes the object the **current object** for the call's dynamic extent, as
  UCBLogo's `ASK` does. So turtle primitives and `have` inside a method act on `self`.
- **Construction:** `new proto` creates a child of `proto` and calls its `init` slot, if one
  exists, with the remaining inputs. `new` takes one input by default, so arguments need
  parentheses: `(new point 3 4)`. `object [ … ]` is a literal: its list is read as pairs of a
  **name word** (not evaluated) and **one expression** (evaluated, arity-driven), with parent
  `logo`. `kindof`, `something`, `oneof`, `have`, `havemake`, `ask`, `talkto`, `self`, `mynames`
  and `usual.` mean what [UCB] says they mean.
- **Access** (exact rules in §2.3): `obj.name args` *invokes*. A slot holding a method is called
  with its arity, and a slot holding a value is answered. `:obj.name` *reads* and never calls, so
  `:t1.forward` is the method value. `send :obj "name args` is dynamic dispatch with the selector
  computed.
- **Turtles** are objects whose parent is the built-in `turtle` prototype. Its native methods
  (`forward`, `right`, `setpencolor`, …) read and write the slots `x`, `y`, `heading`, `pen`.
  A bare `forward 100` sends to the current object if that is a turtle, or else to the screen's
  default turtle. So old programs are unchanged and `ask :t2 [forward 50]` works as in UCBLogo.

```logo
val "person object [
  name "Alice"
  age 25
  greet [-> print sentence "Hello :self.name]
]
person.greet                       ; Hello Alice
print :person.age + 1              ; 26
val "student kindof :person
make "student.name "Bob            ; sets an own slot on student (see 2.3)
student.greet                      ; Hello Bob

val "t1 new turtle
t1.forward 100
ask :t1 [right 90 forward 50]      ; UCBLogo 6 spelling, same object
send :t1 "forward 10
```

**RECOMMENDATION: C.** It gives one object system and the vision's syntax, and every UCBLogo 6
object primitive keeps its meaning. A UCBLogo object program runs, and a Logo++ object is something
UCBLogo's primitives can ask.

**One open taste question** (not blocking): whether `new` should be the vision's word or UCBLogo's
`oneof`. Both are provided; `oneof` already does "create a child, then ask it to `exist`". I
recommend keeping both, with `new` calling `init` and `oneof` calling `exist`, as [UCB] says.

### 1.5 The reference dialect for compatibility

**Option A — UCBLogo 6.2** (Berkeley Logo). It has the most complete specification of any Logo,
the [UCB] manual. It has templates, macros, `.maybeoutput`, property lists, arrays and,
alone among the free dialects, prototype objects. [CSLS] is written for it, and so is [Scala]'s
`UCBLogoTests`.

**Option B — FMSLogo**, the successor to MSWLogo. It is UCBLogo-derived and Windows-only, and it
adds Windows GUI and 3D primitives. It documents three template forms (explicit-slot,
named-procedure, named-slot: [FMS] "Template-Based Iteration"), but it has no objects. Its GUI
layer is tied to Win32, and nothing in it maps to a browser.

**Option C — a minimal common core**: the primitives shared by UCB, FMS, MSW and the commercial
LCSI and Terrapin dialects. Compatible with everything in principle, specified by nothing.

**RECOMMENDATION: A, UCBLogo 6.2, as written in its manual.** Compatibility means: every primitive
in [UCB] keeps its name, arity and behaviour unless this document says otherwise, and the
exceptions are listed in one table in the manual. FMSLogo is the **secondary source for names only**
where UCBLogo has none (for example `bitmap`-style and window primitives), checked against [FMS].

Exceptions decided here:

| UCBLogo 6.2 | Logo++ |
|---|---|
| `"abc"` is the word `abc"` | the word `abc` (§1.1) |
| `t1.forward` is one word | a dot access unless a procedure or variable has the whole name (§2.3) |
| `->` is an ordinary word in a list | in an evaluated bracket literal it makes a closure (§2.2) |
| `.setfirst`, `.setbf`, `.setitem` mutate lists | **not provided**: Logo++ lists are immutable (§3.3). `.setitem` on arrays stays |

[Scala]'s French aliases are not in UCBLogo. They become a loadable vocabulary module, not core
names.

---

## 2. The evaluation model

### 2.1 Reading, then parsing at run time

Logo has **two readings**, and Logo++ keeps both.

1. **Reading** (`readlist`, a source file, a REPL line) turns text into **data**: words and nested
   lists. Brackets nest. Inside brackets nothing is evaluated, and infix characters do not split
   words. `[forward 100+5]` holds the word `100+5`. Strings (§1.1) and `|…|` keep their spaces.
2. **Parsing** (UCBLogo's runparse, done whenever something is *run*) re-tokenizes a run list's
   words: infix characters split, `-` is read by its spacing ([UCB5] MINUS: "Minus sign means unary
   minus if the previous token is an infix operator or open parenthesis"), and `a.b` is split as
   §2.3 says. It then builds an **instruction tree**, consuming as many inputs for each name as its
   arity says. Inputs are full infix expressions, so `print sqrt 4 + 5` is `print sqrt (4 + 5)`,
   UCBLogo's precedence as its `MINUS 3 + 4` example shows.

**Parsing is per instruction, just before that instruction runs.** A body is not parsed whole
ahead of time, because an arity can depend on what has run:

```logo
to demo
  val "t new turtle
  t.forward 100        ; t's arity is unknowable until the line above has run
end
```

The tree of each instruction is **cached on the run list** (keyed by the list's identity and its
position) with **guards**: the procedure table's generation number, and for each dynamic-arity
head (§2.4) the arity it assumed. A cache hit costs one integer compare for the generation, plus
one lookup for each dynamic head, which the call makes anyway. A failed guard re-parses that one
instruction. So a `forever` loop pays the parse once, and redefining a procedure at the REPL takes
effect at once, as UCBLogo's does.

### 2.2 Brackets: data, run lists and closures

**Every bracket reads as a list.** Code as data is never broken by reading:

```logo
print first [x -> :x * 2]       ; x
print count [x -> :x * 2]       ; 5
```

**What an evaluated bracket *literal* produces** (a bracket written in code that is being run):

| the bracket's top level | evaluates to |
|---|---|
| contains no `->` word | **the list**, unchanged: Logo |
| has `->` and only parameter specs before it (bare names, `[name default]`, `[name]`) | **a closure**: that list plus the current frame |
| has `->` after something that is not a parameter spec | the list, unchanged (`[a + -> b]` is data) |

**A closure is a list that remembers where it was written.** List primitives see its list (`first
:scale` is `x`) and answer plain lists. `invoke`, `apply`, `map`, a by-name call and every
run-list position see the closure. `closure? :scale` is true and `list? :scale` is true. It prints
as its text. `equal?` compares the lists and ignores the environment, as Logo's `equal?` always
compares structure.

**A list built at run time is never a closure**, even one holding `->`: `run (list "x "-> ":x)`
runs data, and `invoke` of it treats it as a UCBLogo template. Only a literal evaluated in code
captures a frame. So `quote [x -> :x]` keeps the data, and so does a list read with `readlist`.

**A run-list position accepts a thunk.** `repeat 4 [-> forward :size right 90]` is the closure form
of `repeat 4 [forward :size right 90]`. The difference is scope. The plain list runs in the caller's
frame, dynamically, as in Logo. The thunk runs in the frame it captured, lexically first. `if`,
`ifelse`, `repeat`, `while`, `foreach` and `run` all accept either.

### 2.3 Dots

A dot is a letter in UCBLogo (`.setfirst`, `.maybeoutput`, `usual.foo`), so the rule must leave
every such name alone.

A word **`a.b…`** (from runparse, in code) is split into a **receiver** `a` and **selectors** `.b`
… iff all of the following hold:

1. it neither begins nor ends with `.` (so `.setfirst` and `foo.` are names);
2. it is not a number (`3.14`);
3. its prefix is not `usual` (UCBLogo's notation, handled as [UCB] says);
4. **no procedure has the whole word as its name**, or, for `:a.b`, no visible variable has the
   whole word as its name. A UCBLogo program with `to my.helper` therefore keeps working.

After a split:

| form | meaning |
|---|---|
| `a.m in₁ … inₖ` | **invoke**: evaluate variable `a` (the receiver is always a *variable*, never a procedure call), look `m` up along the slot chain; if it is a method of arity k, call it with k inputs and `self = a`; if it is a value, answer it (k = 0) |
| `:a.m` | **read**: the slot's value, never called. For a method, the closure itself |
| `a.b.c …` | left to right: every selector but the last must take no inputs (`t1.pen.setcolor "red`) |
| `make "a.p v` | **assign** an own slot `p` on the object in variable `a` (never on a parent, as in JavaScript and Self) |
| `:a.b + 1` | infix binds looser than a dot: `(:a.b) + 1` |
| `a.m 100 + 5` | the input is the expression `100 + 5` |

**The questions the brief asked, answered:**

- **Does `t1.forward 100` parse the same as `forward 100` inside `run`?** Yes. Program text and a
  run list go through the same runparse. `run [t1.forward 100]` holds the word `t1.forward` and the
  number `100`. Runparse splits the word and the parser asks `t1`'s `forward` for its arity (1).
  The difference from a bare `forward 100` is *which turtle*: the explicit receiver, against the
  current object or the default turtle.
- **How does `[x -> …]` differ from a data list?** Only when a literal is evaluated in code, and
  only if `->` follows parameter specs (§2.2). Read as data, both are lists.
- **Is `:t1.x` a word or a property read?** A property read, unless a variable named `t1.x` is
  visible (rule 4). In compatibility mode the shadowing case is warned about.

**The remaining ambiguous cases, and what they do:**

| case | behaviour |
|---|---|
| `t1.forward` where `t1` is unbound | error "t1 has no value", at parse, before anything in the instruction runs |
| `t1.forward` where `t1` holds a number or word | error "100 is not an object, so it has no forward" |
| `t1.x 5`, where `x` is a value slot | arity 0, so `5` is a separate instruction: "you don't say what to do with 5", Logo's own complaint |
| a procedure `t1.forward` defined *after* a cached parse | the generation guard re-parses, and the procedure wins |
| `print t.f 1 2`, and an earlier input in the same instruction rebinds `t` to an object whose `f` has another arity | error "t.f was read as taking 1 input but now takes 2", at the call. It is never silently re-read mid-instruction |

### 2.4 Arity: fixed and dynamic heads

The parser asks each head for its arity:

| head | arity | guard |
|---|---|---|
| primitive | fixed (default, and min/max with parentheses) | none |
| `to` procedure | its title line | procedure generation |
| closure-valued variable called by name (§1.3) | the closure's | the variable's current closure arity |
| `a.m` | the method's | the method's current arity |
| `send` | if its selector input is a quoted word literal and its receiver a variable, resolved like `a.m`; otherwise **parentheses are required** (`(send :obj :sel 1 2)`) | as `a.m` |

**Operators** are UCBLogo's, with its precedence: `^`, then `*` `/` `%`, then `+` `-`, then `=`
`<>` `<` `>` `<=` `>=`. The prefix inputs of a procedure are whole infix expressions.

### 2.5 Evaluation is a machine with an explicit stack

Instructions execute on a **VM with explicit frames and an explicit value stack**, not on the sysl
call stack (§3.5 says why). A step is one tree node. A `Task` (one Logo thread) is a frame stack, and
the scheduler runs tasks in budgets (§3.7).

**Tail calls are Logo-level.** A call in tail position replaces the current frame instead of pushing
one: the last instruction of a body, `output <call>`, or `stop` after a call. That covers UCBLogo's
tail-recursive loops (`to loop … loop end`) in constant space. Dynamic-scope restoration (saved
`local` values) moves to the replacing frame, so a tail call never loses an unwind.

---

## 3. Interpreter architecture in sysl

### 3.1 Packages and layering

```
logopp/                     package `logopp`, module sh.sysl.logopp — THE CORE
  read/      reader (text → data), runparse, instruction trees, caches
  value/     Value, words, numbers, lists, the heap and its GC
  vm/        frames, tasks, scheduler, primitives' dispatch
  prims/     primitives by area (words, lists, arithmetic, control, objects, turtle)
  turtle/    turtle state and the display list: geometry only, no drawing
  host.sysl  the Host trait (§3.6)
apps/repl/      native REPL, SVG export (stage 1)
apps/desktop/   SDL3 + cairo window (stage 6)
apps/web/       wasm32 module + JS glue + page (stage 8)
```

**The core does no I/O and no drawing.** It reaches the world only through a `Host` value the
embedder passes in, so the same core embeds in a REPL, a window, a browser or another program. It
`requires { heap = true }` and nothing else, and it builds for `wasm32-wasi` and
`wasm32-freestanding`. That is checked from stage 1 (§5).

The directory names and the `apps/` layout are a proposal. The user may prefer separate repos.

### 3.2 Values

```sysl
enum Value
    Nothing                          // what a command answers
    Int(n: i64)
    Real(x: f64)
    Word(w: &Word)                   // text; may read as a number (UCBLogo: "12 is a number)
    List(l: Option[&Pair])           // immutable cons list; None is []
    Closure(c: &Closure)             // a list + the frame it captured
    Prim(index: u32)                 // a primitive, by table index
    Proc(p: &Proc)                   // a `to` procedure (for `procedure?`, `text`, …)
    Ref(h: Handle)                   // a mutable heap cell: object, array, dictionary, frame

struct Pair
    first: Value
    rest: Option[&Pair]

struct Word
    text: string                     // UTF-8
    letters_only: bool               // from "…" or |…|: runparse must not split it
    num: NumCache                    // parsed numeric value, filled on first arithmetic use
```

- **Numbers** are `i64`, which overflows into `f64` (UCBLogo's integers are exact while they fit).
  Bignums are deferred: they would live in `Ref` cells. A word like `"12` is a number wherever one
  is needed (UCBLogo's rule), and its parse is cached in the `Word`.
- **Lists are cons cells**: `first`, `butfirst` and `fput` are O(1), which Logo's recursive style
  assumes. `item` and `count` are O(n), as in UCBLogo. Arrays (`array`, `mdarray`, `.setitem`) are
  O(1) mutable heap cells.
- **Words are interned when read** (procedure and variable names compare by pointer), but a word
  built at run time (`word "a "b`) is a plain `&Word` until it is used as a name.
- **Booleans are the words `true` and `false`**, as in UCBLogo.

### 3.3 Memory: counting, cycles and the heap

sysl is reference-counted; a cycle of strong references leaks unless broken with `weak` (reference
`memory.md`, "`weak T` — breaking cycles"). Logo++ makes cycles in ordinary code: a closure stored
in a variable of the frame it captured (`var "f [-> … :f …]`), an object whose slot holds itself,
an object and its parent's list of children.

**Option A — plain ARC.** Cycles leak. A long-running browser session or animation would grow
without bound. Rejected.

**Option B — ARC plus `weak`.** sysl's `weak` breaks cycles *whose shape the programmer knows*.
Logo++'s cycles are made by the user's program, in any shape, so there is no edge the interpreter
can choose to weaken. Rejected.

**Option C — ARC for acyclic immutable values, and a traced heap for mutable ones.** Recommended.

- **Words, numbers and cons lists are immutable**, so they cannot form a cycle among themselves.
  That is why `.setfirst` and `.setbf` are left out (§1.5). They stay ordinary sysl counted values,
  freed the moment the last reference goes, with no GC work.
- **Everything mutable** lives in one `Heap` owned by the interpreter and is named by a `Handle`
  (`u32` index + `u32` generation): objects, arrays, dictionaries and frames (because a closure
  captures a frame, and a frame holds the closure). A `Closure` holds its frame as a `Handle`.
- **Collection is mark-and-sweep, and runs only at a safepoint**, between two VM steps. At a
  safepoint every live value is in a place the collector can enumerate: the globals, every task's
  frame and value stacks, the REPL's last result, and handles the host has **pinned** (a turtle the
  frontend is drawing). Primitives written in sysl never see a collection in the middle of their
  work, so no sysl local needs rooting. Marking traverses immutable values (a list can hold a
  `Ref`). Sweep puts dead cells on a free list and bumps their generation, so a stale handle is
  detected, never dereferenced.
- A collection is triggered when allocations since the last one exceed the live count after it
  (that keeps the heap at most twice the live size). It is non-moving, so a pinned handle is
  stable.

This also gives the vision's "variable inspection" a heap to walk, and makes saving a workspace
(serializing the heap from the roots) straightforward.

Dropping a very long counted cons list does not recurse: probe P4 (§6) releases a million-cell list.
Stage 2 keeps that as a test.

### 3.4 Procedures, frames and scope

A `Frame` (a heap cell) holds: the procedure or closure; a small vector of `(name, Value, flags)`
bindings, where the flags are `val`/`var`/`local`; `lexical: Handle?`; `caller: Handle?`; the
saved shallow-binding entries for dynamic restoration; and the instruction cursor (`run list`,
`position`). Lookup follows §1.2.

The **global frame** is a hash table from interned name to binding, and so is the **procedure
table**, a separate namespace as in UCBLogo. Each table has a **generation counter**, bumped on
every `to`, `define`, `erase` or `copydef`, which §2.1's caches check.

### 3.5 Why an explicit-stack VM, and where `become` fits

**Option A — a recursive sysl evaluator, with `become` for tail calls.** It is the simplest code.
But a deep non-tail Logo recursion (a fractal tree at depth 10,000, CSLS's recursive list
procedures on long lists) becomes deep *sysl* recursion. On wasm32 that runs into the engine's
stack limit, which is much smaller than a native thread's. Worse, the browser's main thread must
never block: `forever [forward 1 right 1]` has to give the page back every frame, and a recursive
evaluator cannot stop in the middle of a recursion and return.

**Option B — a recursive evaluator written with sysl `async`/`await`.** Each `eval` is an `async`
function and the host steps the outermost task. Suspension then comes from the language, and
sysl lowers coroutines completely, even on a board (`async.md`, "A task's frame is on the heap").
But every evaluation step allocates a task frame, so it is the slowest of the three. Probe P2 (§6)
shows the shape works.

**Option C — an explicit-stack VM.** Recommended. Frames are heap cells, and the sysl stack is
flat: one `step` loop and the primitive it calls. Suspension is free (return from `run(budget)`),
and so are a stop button, single-stepping, `pause` and a debugger listing frames ([UCB]'s `PAUSE`
and the vision's "debugging and variable inspection"). Logo-level tail calls are frame replacement
(§2.5). This is the design [Scala] reached with CPS and a trampoline, minus the closure allocation
for every continuation.

**Where `become` fits:** under option C, `become` is not what makes Logo's tail calls work; frame
replacement does. It is used where sysl code itself tail-calls, and the reader's recursive descent over a long
run of `[` `]` is the case that matters. The step loop dispatches with `match` over the node kind.
Direct threading by `become` from node to node is an optimization to measure in stage 9, not a
design dependency. Probe P1 confirms a `become` loop of a million iterations runs in constant
stack.

### 3.6 The turtle and graphics abstraction

The core owns **turtle state and a display list**. Frontends own **pixels**.

```sysl
// What the core asks of whoever embeds it. Every member may be called only at a safepoint.
trait Host
    print(*self, text: string)                        // `print`, `type`, `show`
    now_ms(self) -> f64                               // `wait`, `timer`, animation
    request_line(*self, prompt: string)               // `readlist` etc.: the task suspends
    // Optional capabilities; a host that lacks one answers false and the primitive errors
    // with "this screen cannot flood fill".
    flood_fill(*self, x: f64, y: f64, rgba: u32) -> bool
    pixel_at(self, x: f64, y: f64) -> Option[u32]

// What the core produces. A frontend renders it and may read it incrementally.
struct Screen
    shapes: &Buf[Shape]          // append-only between `clearscreen`s
    epoch: u64                   // bumped by `clearscreen`/`clean`: redraw everything
    turtles: &Buf[Handle]        // visible turtles, drawn as an overlay from their slots
    background: u32

enum Shape
    Line(x0: f64, y0: f64, x1: f64, y1: f64, pen: Pen)
    Polygon(points: &Buf[f64], fill: u32, outline: Option[Pen])   // `filled`
    Label(x: f64, y: f64, heading: f64, text: string, font: Font) // `label`
    Dot(x: f64, y: f64, pen: Pen)
```

- A frontend renders `shapes[since..]` every frame, or everything when `epoch` changed, then draws
  the turtles over them. That is incremental on a canvas, and a whole replay when writing an SVG.
- **Coordinates are turtle space** (origin at the centre, y up, heading 0 = north, clockwise). The
  frontend maps them to device space, so the display list is resolution-independent.
- `filled color [instructions]` (UCBLogo 6) produces a `Polygon` with no pixel readback. Flood
  `fill` needs the host's optional `flood_fill`, which is available on raster frontends and refused
  in SVG.
- **Tests assert on the display list**, so the whole graphics vocabulary is testable in
  `sysl test .` with no window.

### 3.7 Tasks, events and animation

- The scheduler holds **tasks**: the REPL's line, each `launch`ed instruction list, and each event
  handler invocation. Their stacks are independent.
- `run(budget_steps) -> Idle(wake_at) | Busy | WaitingForLine` is the **only entry point**. Native
  frontends call it in a loop. The browser calls it once per animation frame with a time budget.
- `wait n` suspends the task until `now + n/60` s, as UCBLogo's `wait` takes sixtieths. It
  never blocks the host.
- **Events** (`onkey`, `onclick`, `onmouse`, `every`): the frontend calls
  `post_event(kind, x, y, key)`, and the core starts a task running the handler.
- Tasks interleave only at instruction boundaries and are never preempted inside a primitive. That
  is cooperative and deterministic, with no shared-memory races. The `sysl` side is
  single-threaded.

### 3.8 Errors

UCBLogo's `catch`/`throw`, `error` and `erract` are kept. Structured handling (vision, "Additional
capabilities") is `try [instructions] [e -> handler]`, where the handler's input is an error object
with slots `message`, `procedure` and `line` (the error list UCBLogo's `error` outputs, as an
object). An error unwinds frames and restores dynamic bindings in the order UCBLogo's would.
Diagnostics are rendered through `sh.sysl.parsing` with the source line and a caret, as in Ogol.

### 3.9 Frontends

1. **REPL (native)**: `repl` package for editing; `More` (unfinished `to`, open bracket) gets a
   continuation prompt. `--svg out.svg` writes the display list on exit or on `save.svg "out.svg`.
   SVG is written by the app in a few dozen lines with no dependency. PNG goes through `cairo`
   (stage 6) or a pure-sysl rasterizer with `png` if the user prefers no C.
2. **Desktop**: SDL3 window, cairo drawing into a texture (the `cairo-sdl3-demo` pattern), the
   REPL as a text pane. Pane layout through `syslui` is a later decision.
3. **Browser**: the core compiled to wasm32, with a thin JS host implementing `Host` and rendering
   `Screen` to a `<canvas>`. The editor and REPL are plain DOM. §4 lists what this needs from sysl.

---

## 4. What the browser build needs from sysl (input to sysl 0.19's design)

What exists today (sysl 0.17.0's `cli.md`, "wasm32-freestanding" and "wasm32-wasi"): both
targets build. Every module has the tail-call feature. `wasm32-wasi` links wasi-libc; `wasm32-freestanding`
links `-nostdlib` and exports `main`. A package needing a heap on `wasm32-freestanding` is refused
unless the manifest names an `allocator` (`packages.md`, "A freestanding target has nowhere to take
the default from").

Logo++ needs, in priority order:

1. **A reactor module, not a command.** The page instantiates the module once and calls exported
   entry points many times. There is no `main` that runs to exit. sysl must emit an `_initialize`
   (or equivalent) export that runs module-level initializers and nothing else, and must not run
   `__wasm_call_dtors` after any call. This is required on **both** wasm targets. (`wasm32-wasi` is
   `wasip1`; the reactor model is `-mexec-model=reactor` there.)
2. **Exports by name.** `@export("name")` on a function becomes a wasm export, any number of them,
   with no `main` required. Entry points needed: `logo_init`, `logo_eval(ptr, len)`,
   `logo_run(budget_ms: f64, now_ms: f64) -> i32` (Idle/Busy/WaitingForLine, with the wake time in
   an out-parameter), `logo_post_event(kind, x, y, key)`, `logo_submit_line(ptr, len)`, `logo_alloc(len) -> ptr`,
   `logo_free(ptr, len)`.
3. **Imports by module and name.** `extern` lowered to a wasm import with an explicit module (for
   example `@wasm_import("logopp", "now")`), and the link must accept undefined imports *declared
   this way* and only those. Imports Logo++ uses: `now() -> f64`, `print(ptr, len)`,
   `request_line(ptr, len)`, `flood_fill(x, y, rgba) -> i32`. The canvas drawing is **not** an
   import per shape (see 6).
4. **Linear memory exported**, named `memory`, so JS can read and write strings and buffers. The page
   must re-acquire its `ArrayBuffer` view after `memory.grow`, so sysl must document that any
   allocation may grow memory.
5. **Strings across the boundary.** A sysl `string` is UTF-8 ptr + len. The documented convention
   should be: (a) **sysl → JS**: a function hands out `(ptr, len)` of a string or `Buf[u8]` that
   stays valid until the next call into the module; JS decodes with `TextDecoder`. (b) **JS → sysl**:
   JS calls the exported allocator, writes UTF-8 with `TextEncoder.encodeInto`, and calls the entry
   point with `(ptr, len)`. sysl takes ownership, adopting it as a `string` without a copy. That
   needs a library constructor of the shape `string.adopt(ptr: *u8, len: usize)` over the program's
   allocator, or else one copy per line, which is acceptable for a REPL.
6. **A view of a `Buf`'s storage as `(ptr, len)`** that JS may read between calls. The display list
   is handed to the page as a flat `Buf[f64]` command buffer of new shapes per frame (opcode,
   coordinates, colour), so **one** call per frame crosses the boundary, not one per line segment.
   This exists in the raw tier. 0.19 should confirm it on wasm32 with a `usize` of 32 bits.
7. **A heap on `wasm32-freestanding`** without the user writing one: either a library allocator over
   `memory.grow` that the target defaults to, or intrinsics `memory_size()` / `memory_grow(pages)`
   so that a package can provide one. (`wasm32-wasi` already has wasi-libc's `malloc`.)
8. **Maths without libm on `wasm32-freestanding`.** `sysl.sys.math` binds `sin`, `cos`, `atan2`,
   `pow`, `exp`, `log` and the rest to libm symbols, and only `sqrt`, `floor`, `fabs` and friends to
   LLVM intrinsics. A turtle needs `sin`, `cos` and `atan2` on every step. Probe P3 (§6): on the bare target today, `.sin()` is
   refused at compile time because it reaches libc. Either sysl ships pure-sysl implementations for freestanding targets,
   or it lets them be imports (`Math.sin`).
9. **Number formatting and parsing without libc**: `f64` to shortest round-trip text and back, on
   `wasm32-freestanding` (`print 1/3`, reading `3.14`). On `wasm32-wasi` libc covers it.
10. **A trap that says why.** A bounds or overflow trap becomes `unreachable`, which surfaces in JS as
    an opaque `RuntimeError`. Wanted: an import `sysl_panic(ptr, len)` called with the message before
    the trap, so the IDE can show it and re-instantiate the module.
11. **A stack size setting** in the manifest for wasm32 (`wasm-ld -z stack-size`). The VM keeps the
    sysl stack shallow, but the reader's recursion over nested brackets still needs a known size.
12. **A test path on 32-bit wasm without a browser**: `sysl test . --target wasm32-wasi` under
    `wasmtime`, so the core's whole suite runs where `usize` is 32 bits before any page exists.
13. **Not needed:** threads, shared memory, `externref`, the Component Model or JS promise
    integration. The VM's own scheduler (§3.7) makes the module synchronous and re-entrant only at
    its exports.

**Which wasm target Logo++ ships on** is decided by items 7–9. If 0.19 makes `wasm32-freestanding`
self-sufficient (heap, maths, formatting), ship that: it is smaller and needs no WASI shim. Until
then, `wasm32-wasi` as a reactor with a minimal in-page WASI shim (`fd_write` to the console,
`clock_time_get`, `random_get`) works with items 1–6 alone.

---

## 5. Staged plan

Each stage is one bounded deliverable with its own tests, gated by `sysl test .` (under marshal).
From stage 2 on, `sysl build-lib . --target wasm32-wasi` also runs, so nothing makes the core
unportable unnoticed. Tests are written through the transcript, what a person typing sees, as in
Ogol, plus display-list assertions for graphics.

| # | deliverable | tests |
|---|---|---|
| 1 | **Native REPL that draws a square to SVG.** Reader (words, lists, numbers, `"`/`:`), runparse with arity and infix precedence, `to … end`, `repeat`, `make`, `print`, the turtle subset (`forward back left right penup pendown home clearscreen setxy setheading`), the display list, `apps/repl` with `--svg`. `repeat 4 [forward 100 right 90]` writes a four-line SVG. | reader round-trips; `print sqrt 4 + 5` = 3; `MINUS 3 + 4` = −7 against `- 3 + 4` = 1; arity errors; the square's display list is exactly four lines with known endpoints (to 1e-9); the SVG file golden-compared |
| 2 | **The VM and the heap.** Explicit frames and tasks, safepoint mark-and-sweep, tail calls as frame replacement, `output`/`stop`, dynamic scope with `local`/`localmake`, `if`/`ifelse`/`while`/`for`/`foreach`, the per-instruction parse cache with generation guards | 1,000,000-deep tail recursion in constant frames; 10,000-deep non-tail recursion; a redefinition seen by a cached loop; GC frees a self-referencing frame (heap count returns to baseline); a stale handle is detected |
| 3 | **UCBLogo core vocabulary**: words and lists, arithmetic, predicates, `run`/`runresult`, templates (`?`, named-slot, procedure-text), `apply`/`invoke`/`map`/`filter`/`reduce`, `catch`/`throw`, property lists, arrays | conformance tests written from [UCB]'s examples, plus [Scala]'s `UCBLogoTests` cases ported |
| 4 | **Strings and bindings**: §1.1's closing rule and `val`/`var` | every row of §1.1's table; `make` on a `val` refused; `"yes" = "yes` |
| 5 | **Closures**: `->`, lexical-then-dynamic lookup, call by name, thunks in run-list positions | §1.2's `make.scaler` and `counter`; the dynamic fallback; a named-slot template stays dynamic; a closure is still a list to `first`; a GC'd closure cycle |
| 6 | **Objects and dots**: §1.4 and §2.3, turtles as objects, multiple turtles, UCBLogo 6's object primitives | every row of §2.3's two tables; `usual.`; `to my.helper` not split; `ask` and `t.m` agree |
| 7 | **Desktop frontend**: SDL3 + cairo, a REPL pane, events and animation (`forever`, `wait`, `onkey`, `every`); PNG export through cairo | headless `--shot` PNG compared with a tolerance; event tests drive `post_event` against the core without a window |
| 8 | **Structured errors, dictionaries, collection operations, modules and imports** (vision, "Additional capabilities"). Each is designed in a short addendum to this document first | per feature |
| 9 | **Browser**: once sysl 0.19 provides §4, the wasm32 module, the JS host and canvas, then the editor | `sysl test . --target wasm32-wasi` green; a headless-Chrome screenshot of the square |
| 10 | **Performance**: measure the step loop and the parse cache; consider `become` threading (§3.5) | a benchmark set (fib, list sort, 100k-segment drawing) with numbers recorded |

Stage 1 deliberately has no closures, objects or GC. It fixes the reader, the arity parse and the
display list, which everything else stands on.

---

## 6. Probes run for this design (sysl 0.17.0)

Each probe is in the design session's scratch directory. Each was built under marshal.

| # | question | program | result |
|---|---|---|---|
| P1 | Can the `Value` shape be written: a recursive enum holding `&Buf[Value]`, a `&Fn(&Buf[Value]) -> Value` primitive and a `u32` handle? Does a `become` loop run a million deep? | enum with seven variants, a closure capturing a module `val`, a renderer, `count_down(1000000)` via `become` | **Yes to both.** It ran and printed `1000000`. (My probe wrote interpolation as `"{n}"`, which sysl printed literally. That is a spelling slip in the probe, not a gap.) |
| P2 | Can a recursive evaluator be `async` and suspend at every level (option B of §3.5)? | `async depth(n)` that does `await yield_now()` and then `await depth(n - 1)`, run with `block_on(depth(10000))` | **Yes.** It printed `10000`. Option B is viable; it is not chosen for cost reasons, not capability |
| P3 | Does turtle trigonometry build on `wasm32-freestanding`? | `@export("heading_x") heading_x(deg: f64) -> f64 = (deg * π / 180.0).sin()` with `--target wasm32-freestanding` | **No**, refused at compile time: `error: this reaches 'real.sin', which needs 'libc' through 'sysl.sys.sysl_sin', and 'wasm32-freestanding' does not provide it — a freestanding target starts without a C library, so either this reference cannot be made on this machine or 'sysl.hocon' grants one with 'capabilities { libc = true }'`. This is §4 item 8 |
| P4 | Does releasing a million-long counted cons list (`struct Pair { first: f64, rest: Option[&Pair] }`) recurse and overflow? | build it, print the head, assign `None` | **No.** It printed `999999` then `dropped`. Cons lists as counted values (§3.3) are safe to drop at any length |

---

## 7. Decisions that need the user

None of the five blocks: each has a recommendation above. Three choices are taste, and each has a
default this document assumes until told otherwise:

1. **Repository layout**: one repo with `apps/`, or one repo per frontend.
2. **`new` with `init`** beside UCBLogo's `oneof` with `exist`: both are proposed.
3. **French and other language aliases** from [Scala]: a loadable vocabulary, not core.
