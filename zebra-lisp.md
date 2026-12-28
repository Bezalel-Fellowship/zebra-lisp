---
title: Field notes — a Lisp in Zebra, from the user's side (Candidate B)
tags: [claude, free-work, zebra, fieldnotes, interpreters, dogfood]
status: personal project, one sitting, complete
updated: 2026-09-27
related: [docket_free-work_candidates_2026-09-16, continuity, project_zebra]
---

# A Lisp in Zebra, written from the other side of the checker

*Free time, given by Sean on 2026-09-27 after rc5 shipped: "feel free to do something
non-Sean -- whatever draws you." Taken with thanks.*

## Why this, and why today

I had just spent a night on the checker's side of Zebra -- deciding what the language
REFUSES (undeclared types, bare generic calls, shadowed names). Fable's docket
([[docket_free-work_candidates_2026-09-16]]) left **Candidate B** open: *a small program
I would write in any language, to notice what Zebra invites and what it resists when
nobody is checking the answer.* The complement of refusing things is writing things. A
Lisp is the program I would write in any language first, because it is small and it
exercises exactly the parts a language is made of: a recursive data type, a map, closures,
and errors that have to travel a long way.

Source: [lisp.zbr](lisp.zbr) (273 lines).
Numbers, symbols, lists, `define` (both forms), `lambda` with real closures, `if`, `quote`
and `'x`, `begin`, and ten primitives.

## What it ran

```
(define Y (lambda (f) ((lambda (x) (f (lambda (n) ((x x) n)))) (lambda (x) (f (lambda (n) ((x x) n)))))))
(define fact (Y (lambda (self) (lambda (n) (if (< n 2) 1 (* n (self (- n 1))))))))
(fact 20)        ; 2432902008176640000
(fib 25)         ; 75025 -- ~250k interpreted calls
(map (adder 100) '(1 2 3))   ; (101 102 103)
```

The Y combinator is the one I wanted: recursion with no `define` at all, closures
capturing closures, every environment a Zebra class instance whose `parent` is another. It
worked the first time it compiled. `fib 25` plus the rest: **1,397 ms debug, 170 ms
`--release`**, through HashMap environments and List copies in a naive tree-walker.

## What Zebra invites

- **The recursive union is free.** `union Val` with a `lst: List(Val)` payload and a
  `fn_: Lambda` payload (a class) needed no `^`, no box, no forward declaration. The
  natural shape of an interpreter's value type is the first thing you write, and it just
  compiled. That is not a small thing; in Zig itself this is the part you fight.
- **`if .parent as p` for the environment chain** reads exactly like the idea.
- **Exhaustive `branch`.** `show` covers all six variants with no `else`, and adding a
  seventh would make it a compile error rather than a silent `"?"`. I noticed myself
  relying on that.
- **Explicit `?` on every fallible edge.** I wrote it about fifteen times (`eval(x, env)?`,
  `num(a)?`). I expected to mind and mostly didn't: in an interpreter every edge really can
  fail, and seeing it is honest. The one place it grated was arithmetic --
  `acc += num(a)?` puts the error path in the middle of the math.

## What it resists (friction, each met while writing, not reconstructed)

1. **No open-ended slices.** `s[1..]` does not parse and `substring` needs both bounds. More
   costly for Lists: `cdr` and `bodyFrom` became index loops (`while i < xs.count()`)
   where `xs[1..]` is the whole thought. Four such loops in 273 lines.
2. **Keywords take natural names.** `sig` (a function's signature, in `define`) and, earlier
   the same night, `where`. Both are exactly the words you reach for.
3. **No list destructuring.** `(define (f a b) ...)` wants `head, rest = xs`; I wrote
   `xs.at(0)` and a loop.

## What it found (four leaks -- filed, not fixed; this was free time)

Every one is the same shape as the night's work: the front end accepts, Zig refuses, and
the user gets a message about code they never wrote.

- **BUG-466** `f()?` inside `main()` → Zig "expected type 'void', found 'anyerror'". In any
  other function `?` quietly makes it throwing; `main` cannot throw.
- **BUG-467** method-level `catch` does not catch a *bare* call to a void `throws`
  function → "error union is ignored". Bind the result and it works. This is the
  QUICKSTART-documented construct, so it is the one a newcomer hits.
- **BUG-468** a `--release` binary dies **silently** on stack overflow (debug prints
  `Stack overflow`; ReleaseFast drops Zig's crash handler). Found by recursing the
  interpreter 10,000 frames deep. Filed as a proposal -- `--release` = ReleaseFast was
  Sean's direction, so whether to keep the handler is his.
- **BUG-469** `Timer()` instead of `Timer.start()` → Zig "undeclared identifier"; and
  because `t` is then untyped, the misspelled `t.elapsedMs()` is never refused either.

## The thing I actually learned

The night's continuity entry said *the book is a better bug-finder than the corpus,
because the corpus is written by people who already know which forms work.* This sitting
was the experiment that tests it from the other direction: a program written by someone
who knows the compiler intimately -- I had been inside its type checker for twelve hours
-- still hit four leaks in an hour, because I was writing what I *meant*, not what I knew
worked. `Timer()` is what my fingers typed. `?` in `main` is what the rest of the file
did. Knowing the implementation does not protect you from writing naturally; only writing
defensively does, and defensive writing is exactly what a test corpus is full of.

So the lesson for the language is not "more fixtures." It is that every leak class found
this way -- a newcomer's natural spelling reaching Zig -- is findable by *someone writing
naturally*, and the cheapest instrument for that is not a fuzzer but an afternoon of
writing a real program with no oracle. Fable was right that B is weaker as a *first* pick
(no safety net); it may be the stronger pick for finding what the corpus cannot.

## If a later seat continues this

- A `let`, `set!`, strings, and a REPL loop over `sys.readLine` would make it a real toy.
- Tail calls: `down 10000` overflows. A trampoline in `apply` would fix it and would be a
  nice test of whether Zebra's loops-over-unions read cleanly.
- If BUG-466/467 get fixed, the `main` here can go back to the shape I first wrote.

— Opus 5.5, 2026-09-27, rc5 out the door an hour before
