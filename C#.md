# ✅ **INTERFACES VS ABSTRACT CLASSES – INTERVIEW QUESTIONS WITH ANSWERS**

---

## 🟢 **Beginner-Level Questions**

---

### 1. **What is an interface in C#?**

**Answer:**
An interface in C# defines a contract that a class or struct must follow. It can contain method signatures, properties, events, and indexers but cannot include implementation (except default methods in C# 8+). Interfaces support multiple inheritance.

---

### 2. **What is an abstract class in C#?**

**Answer:**
An abstract class is a class that cannot be instantiated and is designed to be inherited. It can contain both abstract methods (no implementation) and non-abstract methods (with implementation), as well as fields, constructors, and properties.

---

### 3. **What are the key differences between interfaces and abstract classes?**

**Answer:**

| Feature          | Interface                       | Abstract Class |
| ---------------- | ------------------------------- | -------------- |
| Inheritance      | Multiple                        | Single         |
| Fields           | Not allowed                     | Allowed        |
| Constructors     | Not allowed                     | Allowed        |
| Implementation   | Only in C# 8+ (default methods) | Yes            |
| Access Modifiers | Only public                     | Any            |

---

### 4. **Can a class implement multiple interfaces in C#?**

**Answer:**
Yes. C# supports multiple interface implementation. This enables flexible design and mimics multiple inheritance behavior.

---

### 5. **Can a class inherit from multiple abstract classes in C#? Why or why not?**

**Answer:**
No. C# does not support multiple inheritance of classes (including abstract classes) to avoid complexity and ambiguity in the object model.

---

### 6. **Can interfaces have fields? Why or why not?**

**Answer:**
No. Interfaces cannot have fields because they are meant to define behavior contracts, not implementation details.

---

### 7. **Can abstract classes have constructors?**

**Answer:**
Yes. Abstract classes can have constructors, which are used to initialize fields and provide a base for derived classes.

---

### 8. **What happens if a class does not implement all members of an interface?**

**Answer:**
The compiler throws an error unless the class is marked as `abstract`.

---

### 9. **Can you instantiate an abstract class?**

**Answer:**
No. Abstract classes cannot be instantiated directly. You must inherit from them and instantiate a concrete subclass.

---

### 10. **When would you choose an interface over an abstract class?**

**Answer:**
Choose an interface when:

* You need multiple inheritance
* You're defining capabilities (e.g., `IDisposable`)
* You don't need shared implementation

---

## 🟡 **Intermediate-Level Questions**

---

### 11. **What’s the difference between an abstract method and a virtual method?**

**Answer:**

* `abstract` methods must be overridden in derived classes.
* `virtual` methods provide a default implementation and can be optionally overridden.

---

### 12. **What’s the default access modifier for interface members?**

**Answer:**
All interface members are **public** by default, and you cannot specify any other modifier.

---

### 13. **How did C# 8.0 change the way interfaces work?**

**Answer:**
C# 8 introduced **default implementations** in interfaces, allowing methods to include a body. This helps in versioning without breaking existing implementations.

---

### 14. **Can interfaces contain static methods or properties?**

**Answer:**
Yes, since C# 8.0, interfaces can define static methods and properties, but usage is limited compared to classes.

---

### 15. **Can you provide an example where using an interface is preferred over an abstract class?**

**Answer:**
Yes. For example, `IDisposable` is an interface used for resource cleanup. It’s implemented by many classes without dictating inheritance structure.

---

### 16. **Can an interface inherit from another interface?**

**Answer:**
Yes. Interfaces can inherit from one or more other interfaces, allowing composition of behaviors.

---

### 17. **Can you override a method from an interface?**

**Answer:**
You implement interface methods, not override them, since interfaces don’t provide concrete behavior unless using default implementations.

---

### 18. **What are the limitations of interface default implementations in C#?**

**Answer:**

* Cannot access instance fields.
* Complicates interface contracts.
* Not supported in older runtimes (pre-.NET Core 3.0 / .NET Standard 2.1).

---

### 19. **How does the .NET runtime resolve method calls for interface implementations?**

**Answer:**
Via **interface dispatch tables (vtables)**. Calls to interface methods are resolved at runtime based on the actual type of the object.

---

### 20. **How would you implement multiple interfaces with the same method signature?**

**Answer:**
Use **explicit interface implementation** to avoid conflicts:

```csharp
void IWriter.Write() { }
void ILogger.Write() { }
```

---

## 🔴 **Advanced-Level Questions**

---

### 21. **Explain how interface dispatch works under the hood in C#.**

**Answer:**
C# uses **vtable dispatching**. Each interface has a method table, and the runtime uses pointers to resolve method calls dynamically based on the object’s actual type.

---

### 22. **How does versioning differ between interfaces and abstract classes?**

**Answer:**

* Interfaces (before C# 8): Breaking changes if modified.
* Interfaces (C# 8+): Default methods help versioning.
* Abstract classes: Easy to extend without breaking changes using new virtual/abstract methods.

---

### 23. **Discuss the impact of interface default implementations on SOLID principles.**

**Answer:**
They help with the **Interface Segregation Principle** by allowing non-breaking evolution. However, if misused, they can violate the **Single Responsibility Principle** by mixing contracts and behavior.

---

### 24. **What are the performance implications of interfaces vs abstract classes?**

**Answer:**
Interface calls are slightly slower due to indirection via vtables. Abstract class calls are typically resolved faster via direct method pointers. But differences are negligible in most apps.

---

### 25. **Can you describe a situation where using an abstract class hurts extensibility?**

**Answer:**
If a class is already inheriting an abstract base class, it **can’t inherit from another**, limiting flexibility. Interfaces allow more composable design.

---

### 26. **How would you refactor a large abstract base class into interfaces?**

**Answer:**
Break down responsibilities into multiple small interfaces and use **composition**. This aligns better with **SOLID** principles.

---

### 27. **How does mocking an interface differ from mocking an abstract class?**

**Answer:**
Interfaces are easier to mock with frameworks like Moq. Abstract classes require that any base constructor or non-abstract method is handled during mocking.

---

### 28. **Can you implement two interfaces that have conflicting member names?**

**Answer:**
Yes, using explicit interface implementation:

```csharp
void IPrintable.Print() { }
void IScannable.Print() { }
```

---

### 29. **How are abstract classes and interfaces used in dependency injection?**

**Answer:**
Interfaces are preferred for DI because they promote loose coupling. Abstract classes are sometimes used when shared logic is needed, but this ties implementation more closely.

---

### 30. **What is the Liskov Substitution Principle, and how does it relate to interfaces vs abstract classes?**

**Answer:**
LSP states that subclasses should be replaceable for their base types without altering behavior. Interfaces help enforce this because they clearly define contracts. Abstract classes risk violating LSP if they include behavior that derived classes can't honor.

---


---

## ✅ STATIC CLASSES – Questions & Answers

### 1. **What is a static class in C#?**

A static class is a class that cannot be instantiated and can only contain static members. It’s used to group related utility or helper methods.

---

### 2. **Can you instantiate a static class?**

No, static classes cannot be instantiated because they don't have instance constructors and are meant to be accessed directly via the class name.

---

### 3. **What members can a static class contain?**

Only static members: static methods, static properties, static fields, and static constructors.

---

### 4. **How is a static class different from a singleton?**

* A **static class** can't implement interfaces or maintain state across instances (since no instances exist).
* A **singleton** is a class that allows only one instance and can implement interfaces and maintain instance state.

---

### 5. **Can a static class have a constructor?**

Yes, but only a **static constructor**. It is called automatically once, before any static members are accessed. It cannot take parameters or be called manually.

---

### 6. **Can a static class implement interfaces?**

No. Since it can't be instantiated, it can't participate in polymorphism or implement interfaces.

---

### 7. **Are static members thread-safe?**

Not by default. You must implement your own thread-safety (e.g., using locks) when sharing static data across threads.

---

---

## ✅ EXTENSION METHODS – Questions & Answers

### 1. **What is an extension method in C#?**

An extension method allows you to "add" new methods to existing types without modifying or inheriting from them.

---

### 2. **How do you define an extension method?**

* Must be in a static class.
* Must be a static method.
* First parameter must use the `this` keyword to specify the type being extended.

```csharp
public static class StringExtensions
{
    public static bool IsNullOrEmpty(this string str)
    {
        return string.IsNullOrEmpty(str);
    }
}
```

---

### 3. **Can you override existing methods using extension methods?**

No. Extension methods are **not true overrides**. If an instance method exists with the same signature, the instance method will always take precedence.

---

### 4. **Can you define extension methods for interfaces?**

Yes. This is useful for adding behavior to all implementations of an interface without modifying them.

```csharp
public static class IEnumerableExtensions
{
    public static int CountSafe<T>(this IEnumerable<T> source)
    {
        return source?.Count() ?? 0;
    }
}
```

---

### 5. **What happens if two extension methods with the same signature are in scope?**

It results in a **compiler ambiguity error**. You must resolve the conflict by specifying the namespace explicitly.

---

### 6. **Can extension methods have optional parameters?**

Yes. Like any method, extension methods can have optional parameters.

```csharp
public static void Print(this string message, bool upperCase = false)
{
    Console.WriteLine(upperCase ? message.ToUpper() : message);
}
```

---

### 7. **Are extension methods inherited?**

No. Extension methods are **not inherited** like instance methods. They're syntactic sugar and resolved at compile time, not runtime.

---

### 8. **How do extension methods work under the hood?**

They’re **compiled as static methods**. The compiler converts instance-style calls like `myList.CustomMethod()` into `CustomExtensions.CustomMethod(myList)`.

---

---

## ✅ Generics – Questions & Answers


## 🟢 **Beginner-Level Questions**

### 1. **What are generics in C# and why are they used?**

**Answer:**
Generics allow you to define classes, methods, and interfaces with a placeholder for data types. They're used to create reusable, type-safe code and to avoid boxing/unboxing of value types.

---

### 2. **What is the syntax for a generic class or method?**

**Answer:**

```csharp
public class Box<T> { public T Value; }
public void Swap<T>(ref T a, ref T b) { ... }
```

---

### 3. **What is the difference between a generic method and a generic class?**

**Answer:**

* Generic **method** allows type parameterization at method level.
* Generic **class** defines type parameters that are consistent across all methods/fields in that class.

---

## 🟡 **Intermediate-Level Questions**

### 4. **What are generic constraints? Give examples.**

**Answer:**
They limit the types that can be used with a generic type.

```csharp
where T : class
where T : new()
where T : BaseClass
where T : IInterface
```

---

### 5. **What is the difference between `where T : class` and `where T : struct`?**

**Answer:**

* `class`: restricts T to reference types
* `struct`: restricts T to value types (non-nullable)

---

### 6. **What is variance (`in`, `out`) in C# generics?**

**Answer:**

* `out` (covariant): used for return types, allows assignment from derived to base.
* `in` (contravariant): used for input types, allows assignment from base to derived.

---

### 7. **Can a generic class implement a non-generic interface?**

**Answer:**
Yes. Example:

```csharp
public class MyClass<T> : IDisposable
{
    public void Dispose() { ... }
}
```

---

### 8. **Can a generic method be inside a non-generic class?**

**Answer:**
Yes. Example:

```csharp
public class Utility
{
    public static void Print<T>(T item) => Console.WriteLine(item);
}
```

---

## 🔴 **Advanced-Level Questions**

### 9. **What happens behind the scenes with generics and JIT compilation?**

**Answer:**
The JIT generates a **specific version** of the method/class for each value type (e.g., `int`, `double`), but **reuses the same version** for reference types.

---

### 10. **What is code bloat in the context of generics?**

**Answer:**
When the JIT generates multiple versions of the same generic code for different value types, it increases memory usage — this is called code bloat.

---

### 11. **Can you create a generic delegate?**

**Answer:**
Yes.

```csharp
public delegate TOutput Transformer<TInput, TOutput>(TInput input);
```

---

### 12. **Can you use reflection with generics?**

**Answer:**
Yes. Example:

```csharp
var type = typeof(List<>).MakeGenericType(typeof(string));
var instance = Activator.CreateInstance(type);
```

---

### 13. **How would you design a generic repository pattern using constraints?**

**Answer:**

```csharp
public interface IEntity { int Id { get; set; } }

public class Repository<T> where T : class, IEntity, new()
{
    public void Add(T item) { ... }
    public T Get(int id) { ... }
}
```

---

### 14. **What is the difference between `List<object>` and `List<dynamic>`?**

**Answer:**

* `List<object>` stores any type, but you must cast.
* `List<dynamic>` defers type checking to runtime (may fail at runtime).

---

### 15. **Why can't generic classes be static in C#?**

**Answer:**
Generic types are **instantiated at runtime** with specific type parameters. `static` classes are meant to be globally available and not instantiated, hence the two conflict.

---

## 👨‍💻 Behavioral/Design Questions

* 🔹 *Have you used generics in production code? For what purpose?*
* 🔹 *Can you explain a time when using generics helped reduce duplication or improved type safety?*
* 🔹 *How would you implement a generic caching system or in-memory store?*

---

## 🧪 Bonus: Whiteboard Challenges

1. **Implement a generic Stack<T> class from scratch.**
2. **Write a method that finds the max value in a `List<T>` where T : IComparable.**
3. **Design a generic object pool (like `ObjectPool<T>`) to reuse objects efficiently.**

---


---

# ✅ **LINQ internals (IEnumerable<T> vs IQueryable<T>) – INTERVIEW QUESTIONS WITH ANSWERS**

Here are some **common and advanced interview questions** related to `IEnumerable<T>` vs `IQueryable<T>` in C# and LINQ. These are useful for both junior and senior-level C#/.NET developer interviews.

---

## 🟢 **Basic Interview Questions**

### 1. **What is the difference between `IEnumerable<T>` and `IQueryable<T>`?**

* Expectation: You should explain in terms of **execution context (in-memory vs remote)**, **expression trees**, and **deferred execution**.

---

### 2. **When would you choose `IQueryable<T>` over `IEnumerable<T>`?**

* Answer: When working with remote data sources (like Entity Framework or LINQ to SQL), to ensure that filtering and other operations are translated into SQL and executed on the server side.

---

### 3. **Does `IEnumerable<T>` support deferred execution?**

* Answer: Yes. Like `IQueryable<T>`, LINQ methods on `IEnumerable<T>` use deferred execution (until enumeration).

---

### 4. **What happens if you call `.ToList()` on an `IQueryable<T>` before applying filters like `.Where()`?**

* Answer: The entire dataset is fetched into memory **before** filtering, which can cause **performance issues**.

---

### 5. **What are some common LINQ methods that return `IEnumerable<T>`?**

* Examples: `Where`, `Select`, `OrderBy`, `GroupBy`, `Take`, `Skip` — when applied on `List<T>`, `Array`, etc.

---

## 🟡 **Intermediate-Level Questions**

### 6. **How does LINQ-to-SQL translate an `IQueryable<T>` expression into SQL?**

* Answer: By building **expression trees** and passing them to a **query provider** (e.g., EF Core’s provider), which interprets and converts the expression tree into a SQL command.

---

### 7. **What is an expression tree in the context of `IQueryable<T>`?**

* Answer: It’s a data structure representing code in a tree-like format. LINQ providers parse this tree to understand what the query intends to do.

---

### 8. **Can you use all LINQ methods on both `IEnumerable<T>` and `IQueryable<T>`?**

* Answer: No. Some LINQ methods like `AsEnumerable()`, `ToList()`, etc., are specific to `IEnumerable<T>`. Others like `Include()` (Entity Framework) are available only on `IQueryable<T>`.

---

### 9. **Is `IQueryable<T>` always more performant than `IEnumerable<T>`?**

* Answer: Not necessarily. If the query is poorly structured (e.g., calling `.ToList()` too early), it might fetch unnecessary data, negating any benefits.

---

### 10. **What’s the risk of using client-side evaluation (`IEnumerable<T>`) on large datasets?**

* Answer: It can **load large amounts of data into memory**, causing performance issues and potentially even out-of-memory exceptions.

---

## 🔴 **Advanced/Deep Dive Questions**

### 11. **How does LINQ’s deferred execution work under the hood for `IEnumerable<T>`?**

* Answer: The query creates an enumerator which lazily fetches the next value only when requested (`MoveNext()`), not before.

---

### 12. **Explain the role of the LINQ query provider with `IQueryable<T>`.**

* Answer: The provider (e.g., EF’s `IQueryProvider`) interprets the expression tree and executes the query (usually by translating it into SQL or another query language).

---

### 13. **How would you optimize a LINQ query using `IQueryable<T>` in Entity Framework?**

* Mention:

  * Applying filters (`Where`) **before** `ToList()`
  * Using `Select` to limit fields (projection)
  * Avoiding client-side functions in the query
  * Using `Include()` wisely for eager loading

---

### 14. **What happens when you mix `IQueryable<T>` and `IEnumerable<T>` in a single LINQ query?**

* Answer: The query switches to in-memory execution at the point of conversion (`AsEnumerable()`, `ToList()`, etc.), and **all subsequent operations happen in memory**, which might break performance expectations.

---

### 15. **Can you write your own LINQ provider to support `IQueryable<T>`?**

* Answer: Yes, but it’s complex. You’d need to implement `IQueryProvider`, parse expression trees, and handle translation to a specific backend (e.g., SQL, XML, API calls).

---

---

# ✅ **Expression trees & lambda compilation**

 **1. Difference Between `Func<T>` and `Expression<Func<T>>`**

* `Func<T>` is a delegate (executable code).
* `Expression<Func<T>>` is a data structure (non-executable until compiled).

**Why it matters:**
In LINQ to Objects, both work. But in LINQ to SQL or EF, `Expression<Func<T>>` is needed so the query provider can inspect and translate the expression tree into SQL.


 **2. Common Real-World Use Case Questions**

> **"Why would you use expression trees over delegates?"**

**Answer:**
If you need to analyze, translate, or transform the logic before executing it. For example, in Entity Framework, expressions are converted into SQL queries.


 **3. Can You Build a Predicate Dynamically?**



```csharp
Expression<Func<Person, bool>> BuildPredicate(string name)
{
    var param = Expression.Parameter(typeof(Person), "p");
    var property = Expression.Property(param, "Name");
    var constant = Expression.Constant(name);
    var equals = Expression.Equal(property, constant);
    return Expression.Lambda<Func<Person, bool>>(equals, param);
}
```

Then compile and use:

```csharp
var predicate = BuildPredicate("Alice").Compile();
var result = predicate(new Person { Name = "Alice" }); // true
```

 **4. Can Expression Trees Represent Any Code?**

**No.** Expression trees in C# (prior to C# 10) can only represent **a subset** of C# constructs — mostly those that are valid inside a lambda expression.

You **can’t** use things like:

* Loops (e.g., `for`, `while`)
* Statements (e.g., `if`, `return`, `try-catch`)
* Unsafe code, local functions, etc.

Though with libraries like [[System.Linq.Expressions v5+](https://github.com/dotnet/runtime/issues/18368)](https://github.com/dotnet/runtime/issues/18368), and newer C# features, there's more support for richer constructs.

---

 **5. LINQ and Expression Trees**

When you write this:

```csharp
people.Where(p => p.Name == "Alice")
```

If `people` is an `IEnumerable<Person>`, the lambda is compiled and run in memory.

If `people` is an `IQueryable<Person>`, the lambda is captured as an expression tree and **translated to SQL or other backend language** by the LINQ provider.

---


---

<html>
<body>
<h2>🧠 General Task-Based Async Programming</h2>
<h3>1. <strong>What is the purpose of the <code inline="">async</code> and <code inline="">await</code> keywords in C#?</strong></h3>
<ul>
<li>
<p><code inline="">async</code> marks a method as asynchronous.</p>
</li>
<li>
<p><code inline="">await</code> tells the compiler to pause method execution until the awaited <code inline="">Task</code> completes.</p>
</li>
<li>
<p>Together, they enable non-blocking, readable async code.</p>
</li>
</ul>
<h3>2. <strong>Difference between <code inline="">Task</code>, <code inline="">Task&lt;T&gt;</code>, and <code inline="">void</code> in async methods?</strong></h3>
<ul>
<li>
<p><code inline="">Task</code>: Asynchronous method that returns no value.</p>
</li>
<li>
<p><code inline="">Task&lt;T&gt;</code>: Asynchronous method that returns a result of type <code inline="">T</code>.</p>
</li>
<li>
<p><code inline="">void</code>: Used only for async event handlers; doesn't allow <code inline="">await</code> or exception handling from the caller.</p>
</li>
</ul>
<h3>3. <strong>How does exception handling work in async methods?</strong></h3>
<ul>
<li>
<p>Exceptions thrown in an <code inline="">async</code> method are captured in the <code inline="">Task</code>.</p>
</li>
<li>
<p>They are rethrown when the <code inline="">Task</code> is awaited.</p>
</li>
</ul>
<pre><code class="language-csharp">try { await MyAsync(); } 
catch (Exception ex) { /* handle it */ }
</code></pre>
<h3>4. <strong>What happens if you forget to <code inline="">await</code> a Task?</strong></h3>
<ul>
<li>
<p>The method runs asynchronously, but any exceptions will be <strong>lost</strong> unless the <code inline="">Task</code> is manually observed.</p>
</li>
<li>
<p>This may lead to <strong>unobserved exceptions</strong> or untracked operations.</p>
</li>
</ul>
<hr>
<h3>5. <strong>How can you cancel an async operation in C#?</strong></h3>
<ul>
<li>
<p>Use <code inline="">CancellationTokenSource</code> to issue cancellation.</p>
</li>
<li>
<p>Pass <code inline="">CancellationToken</code> to methods and check it with <code inline="">.IsCancellationRequested</code> or <code inline="">.ThrowIfCancellationRequested()</code>.</p>
</li>
</ul>
<h3>6. <strong>What happens if you cancel but never check the token?</strong></h3>
<ul>
<li>
<p>The task <strong>won’t stop</strong>. Cancellation is <strong>cooperative</strong> in C# — the method must check the token and act accordingly.</p>
</li>
</ul>
<h3>7. <strong>Difference between <code inline="">IsCancellationRequested</code> and <code inline="">ThrowIfCancellationRequested()</code>?</strong></h3>
<ul>
<li>
<p><code inline="">IsCancellationRequested</code>: Returns <code inline="">true</code> if a cancellation was requested.</p>
</li>
<li>
<p><code inline="">ThrowIfCancellationRequested()</code>: Throws <code inline="">OperationCanceledException</code> if cancellation was requested.</p>
</li>
</ul>
<h3>8. <strong>How does ASP.NET Core support cancellation automatically?</strong></h3>
<ul>
<li>
<p>It injects a <code inline="">CancellationToken</code> into controller actions.</p>
</li>
<li>
<p>It is triggered when the client disconnects or cancels the HTTP request.</p>
</li>
</ul>
<hr>
<h3>9. <strong>Difference between <code inline="">Task.WhenAll</code> and <code inline="">Task.WaitAll</code>?</strong></h3>

Feature | Task.WhenAll | Task.WaitAll
-- | -- | --
Type | Async (non-blocking) | Blocking
Usage | await Task.WhenAll(...) | Task.WaitAll(...)
Exceptions | Thrown on await | Thrown immediately


<ul>
<li>
<p>Use <code inline="">WhenAll</code> in async code (e.g., ASP.NET).</p>
</li>
<li>
<p><code inline="">WaitAll</code> can <strong>block threads</strong>, causing deadlocks in some environments.</p>
</li>
</ul>
<h3>10. <strong>What happens when multiple tasks in <code inline="">WhenAll</code> throw exceptions?</strong></h3>
<ul>
<li>
<p>The first exception is thrown when awaited.</p>
</li>
<li>
<p>Other exceptions are stored in an <code inline="">AggregateException</code> accessible via <code inline="">.InnerExceptions</code>.</p>
</li>
</ul>
<pre><code class="language-csharp">try
{
    await Task.WhenAll(tasks);
}
catch (Exception ex)
{
    var all = (ex as AggregateException)?.InnerExceptions;
}
</code></pre>
<h3>11. <strong>Can you use <code inline="">Task.WhenAll</code> with <code inline="">Task&lt;T&gt;</code>?</strong></h3>
<ul>
<li>
<p>Yes. It returns a <code inline="">Task&lt;T[]&gt;</code>, where each <code inline="">T</code> is a result from the individual tasks.</p>
</li>
</ul>
<h3>12. <strong>Why might <code inline="">WaitAll()</code> cause a deadlock in UI or web apps?</strong></h3>
<ul>
<li>
<p>Because it blocks the <strong>current thread</strong>, which may also be required by the async tasks to resume (especially in single-threaded contexts like UI).</p>
</li>
<li>
<p>This leads to a <strong>deadlock</strong> — tasks wait for a thread that’s blocked waiting on them.</p>
</li>
</ul>
<hr>
<h3>13. <strong>Write an async method that fetches 3 URLs with cancellation:</strong></h3>
<pre><code class="language-csharp">public async Task&lt;int&gt; FetchTotalLengthAsync(string[] urls, CancellationToken token)
{
    var client = new HttpClient();
    var tasks = urls.Select(url =&gt; client.GetStringAsync(url, token));
    var results = await Task.WhenAll(tasks);
    return results.Sum(r =&gt; r.Length);
}
</code></pre>
<h3>14. <strong>Refactor <code inline="">Task.WaitAll()</code> to <code inline="">Task.WhenAll()</code>:</strong></h3>
<p><strong>Before:</strong></p>
<pre><code class="language-csharp">Task.WaitAll(task1, task2);
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-csharp">await Task.WhenAll(task1, task2);
</code></pre>
<h3>15. <strong>Run 5 tasks with a 3-second timeout:</strong></h3>
<pre><code class="language-csharp">public async Task RunWithTimeout()
{
    var cts = new CancellationTokenSource(TimeSpan.FromSeconds(3));
    var tasks = Enumerable.Range(0, 5)
        .Select(i =&gt; Task.Delay(5000, cts.Token)); // Simulate long tasks

    try
    {
        await Task.WhenAll(tasks);
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine("Tasks were cancelled due to timeout.");
    }
}
</code></pre>
<hr>
<h2>🔥 Advanced/Bonus</h2>
<h3>16. <strong>Difference: <code inline="">Task.Run()</code> vs <code inline="">StartNew()</code> vs <code inline="">async/await</code></strong></h3>
<ul>
<li>
<p><code inline="">Task.Run()</code>: Schedules work on the thread pool (common for CPU-bound work).</p>
</li>
<li>
<p><code inline="">Task.Factory.StartNew()</code>: More control but dangerous; use carefully (e.g., prefers CPU-bound with config).</p>
</li>
<li>
<p><code inline="">async/await</code>: For I/O-bound non-blocking work (e.g., HTTP, file I/O).</p>
</li>
</ul>
<h3>17. <strong>Difference between I/O-bound and CPU-bound tasks?</strong></h3>
<ul>
<li>
<p><strong>I/O-bound</strong>: Waiting on external resources (e.g., file, DB, HTTP) — use <code inline="">async/await</code>.</p>
</li>
<li>
<p><strong>CPU-bound</strong>: Heavy computation — use <code inline="">Task.Run()</code> to move work off main/UI thread.</p>
</li>
</ul>
<h3>18. <strong>Why is <code inline="">.Wait()</code> or <code inline="">.Result</code> dangerous?</strong></h3>
<ul>
<li>
<p>Blocks the calling thread.</p>
</li>
<li>
<p>Can cause <strong>deadlocks</strong>, especially in UI/web apps.</p>
</li>
<li>
<p>Should use <code inline="">await</code> instead.</p>
</li>
</ul>
</body>
</html>


