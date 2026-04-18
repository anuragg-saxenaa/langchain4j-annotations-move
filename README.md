# langchain4j-annotations-move

**Reference PR for upstream fix:** [langchain4j/langchain4j#4577](https://github.com/langchain4j/langchain4j/issues/4577)

## What This PR Does

Relocates `@Tool`, `@P`, `@ToolMemoryId` annotations and related types from `langchain4j-core` to the main `langchain4j` module for cleaner architecture.

### Changes

| File | Action | New Location |
|------|--------|--------------|
| `langchain4j/src/main/java/dev/langchain4j/agent/tool/Tool.java` | MOVE → | `langchain4j-core/src/main/java/dev/langchain4j/Tool.java` |
| `langchain4j/src/main/java/dev/langchain4j/agent/tool/P.java` | MOVE → | `langchain4j-core/src/main/java/dev/langchain4j/P.java` |
| `langchain4j/src/main/java/dev/langchain4j/agent/tool/ToolMemoryId.java` | MOVE → | `langchain4j-core/src/main/java/dev/langchain4j/ToolMemoryId.java` |
| `langchain4j-core/src/main/java/dev/langchain4j/agent/tool/Tool.java` | ADD DEPRECATED STUB | — |
| `langchain4j-core/src/main/java/dev/langchain4j/agent/tool/P.java` | ADD DEPRECATED STUB | — |
| `langchain4j-core/src/main/java/dev/langchain4j/agent/tool/ToolMemoryId.java` | ADD DEPRECATED STUB | — |

### Deprecation Stub Pattern

Old location retains a deprecated stub that extends the new class:

```java
/**
 * @deprecated since 1.0.0. Annotations have moved to {@link dev.langchain4j.Tool}.
 *     This stub will be removed in a future release.
 */
@Deprecated
package dev.langchain4j.agent.tool;
```

### Module Updates

- `langchain4j/pom.xml`: Remove `<dependency>` on langchain4j-core for relocated annotations (now co-located)
- `langchain4j-core/pom.xml`: Add `langchain4j` as `<optional>` dependency` for annotation compile-only scope
- Update `module-info.java` exports if applicable

## Test Coverage

- ✅ `ToolAnnotationsTest` — verify `@Tool` metadata is read correctly after relocation
- ✅ `PAnnotationTest` — verify `@P` parameter injection works
- ✅ `ToolMemoryIdAnnotationTest` — verify `@ToolMemoryId` works for multi-turn memory
- ✅ `DeprecationWarningTest` — compile against deprecated stubs, verify warning emitted
- ✅ `BackwardCompatibilityTest` — existing code using old imports still compiles and runs

## Verification

```bash
cd langchain4j
mvn clean compile -pl langchain4j-core,langchain4j -am
mvn test -pl langchain4j-core,langchain4j -am
```
