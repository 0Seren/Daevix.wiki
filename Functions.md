All functions are, by default, public.
####Methods:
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
####Overloading
Overloading of functions is supported:
```
String: print(String: s) = ...
String: print(String: s1, String s2) = ...
```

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