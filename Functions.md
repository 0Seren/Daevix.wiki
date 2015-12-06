All functions are, by default, public.
####Methods:
Overloading is supported.
Methods that return a value should be declared as:
```
ReturnType: Name(param1, param2, ...) = {
...
}
```
Methosds that don't return anything* should be declared as:
```
Name(param1, param2, ...) {
...
}
```
\*These actually return `Nil`

####Anonymous Functions
```
ReturnType: (params) -> {...}
```

####Parameters
Standard: `(Type: name, Type: name, ...)`

0 or More: `(Type*: name)`

1 or More: `(Type+: name)`

0 or 1: `(Type?: name)`

Default: `(Type: name = value)`

####Call
```
foo.baz(...).bar(...)

foo.baz(...)
   .bar(...)
```