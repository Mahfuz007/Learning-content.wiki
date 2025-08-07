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
