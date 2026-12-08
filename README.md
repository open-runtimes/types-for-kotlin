# Types for Kotlin

Types for Kotlin [Open Runtime](https://github.com/open-runtimes/open-runtimes/)

## Installation

The runtime supplies these classes, along with Javalin and Gson, at run time. Add this package as a compile-time-only dependency so your function does not bundle a second copy of them.

Replace `VERSION` with the release you target.

Gradle:

```groovy
dependencies {
    compileOnly 'io.openruntimes:types-for-kotlin:VERSION'
}
```

Maven:

```xml
<dependency>
    <groupId>io.openruntimes</groupId>
    <artifactId>types-for-kotlin</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```
