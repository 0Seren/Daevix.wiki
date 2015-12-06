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
Visible to the whole class.
```
class Name {
  Type: name = value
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
Type: name = Type(params)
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