# Technical Info about the compiler.

The BC Compiler is a compiler that targets the Synacor VM.
It compiles a language named BC to synacor bytecode that can be run on any spec-compliant Synacor VM that was build for the [Synacor Challenge](https://challenge.synacor.com/).

The syntax is loosely based on C except where parsing convenience is concerned. EG deref is ~ instead of * as it is in c.
The idea of pointers are also used heavily as in c, but the ways they are declared are different. They are implemented with a C# generics-like syntax where you have a pointer to `T` `ptr<T>`. At the time of creation, I thought this was more readable. jury's still out here.

The compiler somewhat crudely written in C#. It emits assembly code that can then be fed into the assembler in the repo to create a binary.

## Built in types
> `int`

> `string`

> `ptr<T>`

> `func<Tin.., Tout>`


## Custom Data structures
structs or `types` as they are called in BC are created with the `type` keyword. No need for any `typedef`stuff. As soon as they are declared, they can be used to bind variables. Only major difference from C here is that fields are separated with commas instead of semicolons. No initializer syntax is present yet.
```c
type person
{
  int age,
  string name
}
```