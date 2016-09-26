# Static imports used:
```java
import com.github.jonathanxd.codeapi.CodeAPI.*;
import com.github.jonathanxd.codeapi.helper.PredefinedTypes.*;
import java.lang.reflect.Modifier.*;
```
# Basics

**Simple class**

```java
//PUBLIC - Public class (Modifier).
//com.MyClass - Qualified Class Name.
TypeDeclaration decl = aClass(PUBLIC, "com.MyClass");
```

**Fields**
```java
// Create source code of class
CodeSource source = sourceOfParts(
  // PRIVATE | FINAL - private final field (modifier)
  // STRING - Field value type
  // myField - Field name
  // Literal - JVM Literal
  //   Literals.STRING - JVM String literal.
  //     Hello - Literal value
  field(PRIVATE | FINAL, STRING, "myField", Literals.STRING("Hello"))
);
TypeDeclaration decl = aClass(PUBLIC, "com.MyClass", source);
```

**WIP**