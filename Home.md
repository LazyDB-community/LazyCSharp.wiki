Welcome to the LazyCSharp wiki!

Getting started with LazyDB in C#

## Requirements

* A working LazyDB server, that you can get on https://lazydb.com    
* A C# project compatible with .NET 5.0

## Getting Started

Using LazyDB in C# is really easy, you only need to create a Database object!

```c#
Database db = new Database("youtproject.lazydb.com", 42600, delegate (Object s) {
    Console.WriteLine("Connection to your LazyDB server established!");
});
```