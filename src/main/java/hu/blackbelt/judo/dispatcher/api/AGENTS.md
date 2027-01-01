# AGENTS.md — `src/main/java/hu/blackbelt/judo/dispatcher/api`

Dispatcher API: the operation call contract, context and variable access, sequences, principals and business errors.

| File | Purpose |
| --- | --- |
| `BusinessException.java` | Runtime exception with `type`, `errorCode`, `details`, `throwable` and `locale`. All-args constructor only. |
| `Context.java` | Key-value context: `get`, `getAs`, `put`, `putIfAbsent`, `remove`, `removeAll`. |
| `Dispatcher.java` | Calls operations by fully qualified name with an exchange map. Key constants: `__this`, `__entityType`, `__principal`, `__actor`, `__variables`, `__headers`. Offers two `coerce` overloads. |
| `FileType.java` | `@Builder` value for a file: `id`, `fileName`, `size`, `mimeType`. |
| `JudoOperation.java` | Method annotation with one `value()`, available at runtime. |
| `JudoPrincipal.java` | `Principal` built with `@Builder`. `name` and `attributes` are `@NonNull`. `getName` returns `name`. |
| `Sequence.java` | `Sequence<T>` with `getNextValue`, and `getCurrentValue` that throws `UnsupportedOperationException` by default. Defines `DEFAULT_START` and `DEFAULT_INCREMENT` as 1. |
| `VariableResolver.java` | One method `resolve(Class, category, key)` for typed variable lookup. |
