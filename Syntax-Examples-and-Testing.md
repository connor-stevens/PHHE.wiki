We need a general idea of the syntax of this language before we can start writing a parser for it. Knowing how the language 'feels' will also help us make decisions on what to include. So here's a preliminary idea of how these things could fit together:

```cr
# I'm thinking units would be types, most of them backed by a 64-bit float (i.e. double)
# There are obviously lots of function keywords to pick from, but `fun` seems like the most fun
fun sqr<X: Length>(x: X) -> X*X {
    x*x
}
# Alternatively, a more functional syntax could be nice for these short functions:
fun sqr<X: Length)(x: X) -> X*X = x*x
# Or we could go all the way:
sqr : (X: Length) => X -> X*X
sqr x = x*x
# Or:
let sqr: <X: Length> X -> X*X = x*x
# But for now I'll assume we don't want super functional

# There are three common ways to do blocks:
# - Curly braces {}
# - Intentation (Python style)
# - `end` keyword (Ruby style)
# Curly braces have the advantage that editors usually show you the matching one when you select it
# That makes it easier to see which block is which
fun foo(bar: int) -> [Meters]:
    # Since it's statically typed, we declare variables before we use them
    # We could use `var` and `val` for mutable and immutable
    var i = 0 # We didn't specify units, so this is a dimensionless `int`, used e.g. for counting
    val max = bar
    # Or `let` and `let mut`, or something else
    let mut ret = []
    let m = 1m # We used the `m` extension, so this is Meters

    while i < max
        # I don't know whether we want methods/associated functions
        # If not, this would probably be push(ret, m)
        ret.push(m)
        m += 0.5m # m is immutable, so this wouldn't compile
        i += 1
    end # This is a Ruby-style block

    ret # We could have `return`, but I personally like using the last expression as the return value

# One advantage to `let` and `let mut` is that we can specify centain arguments as mutable,
# and the rest are immutable by default
fun in_place_add<X: Add>(mut a: X, b: X) {
    a += b
}

# We probably don't want fully object-oriented, but user-defined types are nice
struct Vec2 {
    x: Meters
    y: Meters
}

# I've been using <> syntax for type arguments in a couple of the above functions,
#  and some sort of traits/typeclasses/interfaces, which is probably pretty important with units
#  so that a function can take, say, any length value as an argument
trait Add {
    # I have no idea what syntax we want here, this is just a placeholder
    fun add(Self, Self) -> Self
}

Add for Vec2 {
    # We would call this as `foo.add(bar)`, so maybe the `self` parameter is special
    fun add(self: Vec2, other: Vec2) -> Vec2 {
        Vec2 {
            x: self.x + other.x
            y: self.y + other.y
        }
    }
}

# Another syntax option for traits that I just thought of:
trait Add<T, U, R> {
    fun add(T, U) -> R
}
# This way we support traits with multiple type arguments
instance Add<Vec2, Meters, Vec2> {
    # Probably called as add(a,b)
    fun add(a: Vec2, b: Meters) -> Vec2 {
        Vec2 {
            x: a.x + b
            y: a.y + b
        }
    }
}

# For multiple outputs from one file, we could have separate entry points within one codebase:
fun main_client()
    print("Running client")

# And then specify which ones compile to which targets in the build file
fun main_server()
    print("Running server")
```

And for the style guide thing, we would have a file for the build system:

```toml
# foo.toml

[project]
name = "foo"
version = "0.1.2"

# We can specify however many outputs we want
[project.client]
entry = "main_client"
target = "wasm"

[project.server]
entry = "main_server"
target = "llvm"

[style]
variableCase = "snake_case" # These would maybe be optional, but enforced when present
functionCase = "camelCase"
typeCase = "PascalCase"
indentation = "\t"
english = "UK" # This could change Meter to Metre or something

[dependencies]
bar = "1.8.3"
baz = "4.2"
```
Of course, this is all just preliminary and we don't have to use any of it. Still, I think it's important to get something down before we start coding.