# ShereSoft.DeepCloning
The .NET library provides a set of methods to deep-copy an instance of any object. The core execution is written in C#, and the implementation for cloning is created in Common Intermediate Language (.NET Assembler) at runtime for each type requested. Thus, the performance is equivalent to hand-written code. It does not use any external libraries.

|Supported Cloning|Examples|
|-----|-----|
|Primitives|```int```, ```double```, ```decimal```, ```bool```, ```Enum```, ```uint```, ```IntPtr```|
|Complex Structs|```struct Test { public int Value { get; set; } }```|
|Nullable Structs|```int?```|
|Arrays|```int[]```|
|Jagged Arrays|```double[][]```|
|Multidimensional Arrays| ```string[,]```, ```string[,,,]```|
|Read-Only Properties|```public int ReadOnly { get; }```, ```public int ReadOnly { get; private set; }```, ```public int ReadOnly { init; }```|
|Parameterized Constructors|```class Test { public Test(int value) { } }```|
|Base Type or Interface Properties with Derived Instance|```public BaseClass Value { get; } => new DerivedClass()```, ```public IList<int> => new List<int>()```|
|Reuse within|```public TestClass Value { get; set; } public TestClass Copy => Value }```|
|Circular References|```public TestClass Self { get; set; }```|
|Overridden Properties|```public override TestClass Value { get; set; }```|
|Object Instances|```new object()```|
|Singleton Reuse (By default)||
|String Deep Copy (Optional)||
|Anonymous Types|```new { Value = 123 }```|
|Non-Public Fields|```private int _value;```|

## Comparison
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
