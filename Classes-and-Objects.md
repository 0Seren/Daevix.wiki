####Standard
```
class Name {
  ...
}
```
####Generics
```
class Name<T, ...> {
  ...
}
```
####Singleton
```
singleton Name {
  ...
}
```
####Object Data Members
Visible to the whole class and, defaultly, other classes of the same name.
```
class Name {
  Type: name = value
  private[this] Type: name2 = value
  ...
}
```
####Constructors
Singleton constructors will be run when the program starts and cannot have parameters. All others will be run when declared. A create method with no parameters will be called when variables are not assigned immediately.
```
class Foo {
  create {
    ...
  }
  create(params) {
    ...
  }
}
```
####Destructors
Singleton destructors will be run when the program ends. All others will be run when out of scope or manually called. Destructors can have parameters, but one without will be the default one called.  
```
class Foo(params) {
  destroy {
    ...
  }
  destroy(params) {
    ...
  }
}
```
Destructors are optional and should only be used when you want to perform some special action at the end of an objects' life or when you want to manually control garbage collection. Creating an object with no destroy method is perfectly acceptable.
####Declarations
```
Type: name
Type: name = [params]
Type: name = new Type(params)
```
####Destructions
```
{
  Type: name1
} #destroyed here

Type: name2
name2.destroy(params?)
```
####Abstract
```
abstract class Name {
  abstract ReturnType: name1()
  abstract name2()
}
```
####Inheritance
```
class Name extends Foo, Bar, Baz {
  ...
}
```
By default all functions will override superclass' definitions. To call a super class, do:
```
class Foo {
  String: print() = ...
}

class Baz {
  String: print() = ...
  String: print_twice() = ...
}

class Name extends Foo, Baz {
  String: print1() = {
    super.print()
    ...
  }
  String: print2() = {
    ...
    super[Baz].print()
  }
  String: print_twice() = {
    super.print_twice()
  }
}
```
Super, unless specified otherwise, will refer to the first class in the extends list that has the method. So `super.print()` in the above example is equivalent to `super[Foo].print()` and `super.print_twice()` is equivalent to `super[Baz].print_twice()`. It's not recommended that you do this as a change in the extends list could result in unwanted behavior. 
####Call Function
```
class Foo { 
  call(Int: i) { ... }
  Foo: call(String: s) = ... 
}
singleton Foo {
  call(String: s) { ... }
  Foo: call(Int: i) = ...
}
Foo("blue") #will invoke 'call(String: s)' in the singleton.
Foo: f = Foo(5) #will invoke 'Foo: call(Int: i)' in the singleton.
f(7) #will invoke 'call(Int: i)' in the class.
Foo f2 = f("red") #will invoke 'call(String: s)' in the class.
```