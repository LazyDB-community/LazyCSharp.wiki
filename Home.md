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

Once you initialized the database, you can use any command, here is an example of the login command :

```c#
callback.success = delegate (Newtonsoft.Json.Linq.JToken s) {
    Console.WriteLine(s);
};

callback.fail = delegate (Newtonsoft.Json.Linq.JToken s) {
    Console.WriteLine(s);
};

db.connect("email", "password", callback);
```