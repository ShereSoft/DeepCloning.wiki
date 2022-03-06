The .NET library provides a set of methods to deep-copy an instance of any object. The core execution is written in C#, and the implementation for cloning is created in Common Intermediate Language (.NET Assembler) at runtime for each type requested. Thus, the performance is equivalent to hand-written code. It does not use any external libraries.

## Examples of Supported Objects
|Kind of Type|Examples|
|-----|-----|
|Primitives|```int```, ```double```, ```bool```, ```byte```, ```uint```, ```IntPtr```|
|Simple structs|```decimal```, ```Enum```,```DateTime```, ```Guid```|
|Complex structs|```struct Test { public int Value { get; set; } }```|
|Nullable structs|```int?```, ```ComplexStruct?```|
|Arrays|```int[]```, ```string[]```, ```ComplexClass[]```, ComplexStruct[]|
|Jagged arrays|```double[][]```, ```string[][]```, ```ComplexClass[][]```, ComplexStruct[][]|
|Multidimensional Arrays| ```string[,]```, ```string[,,,]```|
|Read-Only property with getter|```public int ReadOnly { get; }```|
|Read-Only property with private setter|```public int ReadOnly { get; private set; }```|
|Read-Only property with init|```public int ReadOnly { init; }```|
|Parameterized constructors|```public Test(int value) { }```|
|Derived defined as base|```public BaseClass Value { get; } => new DerivedClass()```|
|Class defined as interface|```public IList<int> => new List<int>()```|
|Reused references within instance|```public TestClass Value { get; set; } public TestClass Copy => Value }```|
|Circular references|```public TestClass Self { get; set; }```|
|Overridden properties|```public override TestClass Value { get; set; }```|
|Object instances|```new object()```|
|Singleton reuse (By default)|public static readonly Options None = new Options();|
|String deep copy (Optional)|new String(value.ToCharArray())|
|Anonymous|```new { Value = 123 }```|
|Dynamic|```(dynamic)new { Value = 123 }```|
|Non-Public fields|```private int _value;```|

## Performance and Feature Comparison
***
The following Nuget libraries were evaluated for functionality and performance:
|Library|Comments|
|-----|-----|
|ShereSoft.DeepCloning 1.0.2|Fastest and most feature-rich of all|
|ObjectCloner 2.2.2|Error on copying multi-dimensional arrays of non-primitive types. Shallow clones when declaring type of System.Object. Thus, anonymous objects cannot be cloned properly.|
|Skelp.MirrorClone 1.1.0|Deep-Copying fails when property is defined as a base type.|
|AnyClone 1.1.2|Does not maintain shared references. (Deep-copies every instance.)|
|DeepCopy.Expression 1.3.0|Cannot handle circular references. Shallow clones when declaring type of System.Object.|
|ObjectClone 1.0.0|Throws exceptions for multidimensional arrays and some other values.|

Performance is measured by cloning the following object 10 times in a loop after a warmup.
|Library|Performance(0-100: 0 as fastest and 100 as slowest)|
|-----|-----|
|ShereSoft.DeepCloning 1.0.2|0|
|ObjectCloner 2.2.2|50|
|Skelp.MirrorClone 1.1.0|100|

> ObjectCloner 2.2.2 comes close to ShereSoft.DeepCloning for performance and type coverage.

## Framework Support
***
* .NET 6
* .NET 5
* .NET Core 3.1
* .NET Framework 4.8
* .NET Framework 4.7
* .NET Framework 4.6
* .NET Framework 4.5

## Versioning
***
|Version|Description|Example|
|-----|-----|-----|
|Revisions|Bug fixes, performance improvement, refactoring|1.0.1|
|Minor Updates|New Features with or without some revisions|1.1.0|
|Major Updates|New Features with or without some breaking changes and revisions|2.0.0|

> Minor changes do not include breaking changes, but bug fixes may introduce behavior changes, Please always run tests thoroughly after updating the library.