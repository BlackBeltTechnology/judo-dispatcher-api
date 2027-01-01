# JUDO Dispatcher API - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-dispatcher-api
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. Defines the core API contracts for the JUDO Dispatcher component, which routes incoming API calls to appropriate actions (recursive dispatch calls or direct database operations)
2. Provides interfaces for operation dispatching (`Dispatcher`), thread-safe context management (`Context`), sequence generation (`Sequence`), and environment variable resolution (`VariableResolver`)
3. Includes lightweight model classes for security principals (`JudoPrincipal`), domain exceptions (`BusinessException`), file metadata (`FileType`), and an operation annotation (`JudoOperation`)
4. Packaged as an OSGi bundle for deployment in the JUDO-NG runtime platform
5. Part of the [judo-community](https://github.com/BlackBeltTechnology/judo-community) ecosystem

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-dispatcher-api/
├── src/
│   ├── main/java/hu/blackbelt/judo/dispatcher/api/   # Public API (8 files)
│   └── test/java/                                      # JUnit 5 tests
├── .github/
│   └── workflows/                                      # CI/CD GitHub Actions
├── openspec/                                           # OpenSpec configuration
├── pom.xml                                             # Maven build definition
├── README.md                                           # Project documentation
└── CONTRIBUTING.md                                     # Contribution guide
```

## Core Modules

This is a single-module project (no Maven submodules). All source lives in `hu.blackbelt.judo.dispatcher.api`:

### Interfaces

| Type | Purpose |
|------|---------|
| `Dispatcher` | Routes API calls to operations via `callOperation()`; performs type coercion via `coerce()` |
| `Context` | Thread-safe key-value store for passing state through dispatch chains |
| `Sequence<T>` | Generates sequential values by name (`getNextValue`/`getCurrentValue`) |
| `VariableResolver` | Resolves typed environment variables by category and key |

### Classes

| Type | Purpose |
|------|---------|
| `JudoPrincipal` | Security principal (implements `java.security.Principal`) with name, realm, client, and attributes map |
| `BusinessException` | Domain exception (extends `RuntimeException`) with type, errorCode, details map, and locale |
| `FileType` | File metadata container with id, fileName, size, and mimeType (Lombok `@Builder`) |

### Annotation

| Type | Purpose |
|------|---------|
| `@JudoOperation` | Runtime-retained method annotation marking Dispatcher operations; carries the operation's fully qualified name |

## Technology Stack

### Core Technologies
- **Java 21** — compilation target
- **OSGi** (org.osgi.core 6.0.0, osgi.cmpn 6.0.0) — bundle packaging and service component annotations
- **Eclipse EMF** (org.eclipse.emf.ecore 2.12.0) — EMF model types referenced in Dispatcher interface
- **Google Guava** (30.0-jre) — runtime utility library
- **Gson** (2.9.1) — JSON serialization
- **SLF4J** (2.0.16) — logging facade
- **Lombok** (1.18.48) — `@Builder`, `@Getter`, `@AllArgsConstructor` code generation

### Build & Quality
- **Maven 3.9.4** with Maven Wrapper (`./mvnw`)
- **JUnit 5** (5.9.1) — unit testing
- **Mockito** (5.25.0) — mocking framework
- **Hamcrest** (2.2) — matcher assertions
- **JaCoCo** (0.8.16) — code coverage
- **SonarQube** (sonar-maven-plugin 3.9.1.2184) — static analysis
- **maven-bundle-plugin** (5.1.8) — OSGi bundle generation
- **flatten-maven-plugin** (1.3.0) — CI-friendly POM flattening

## Build Commands

```bash
# Run tests
./mvnw clean test

# Full build and install to local repository
./mvnw clean install

# Run a single test class
./mvnw test -Dtest=MyTestClass

# Run a single test method
./mvnw test -Dtest=MyTestClass#myMethod

# Code quality analysis
./mvnw sonar:sonar
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | GPG-signs build artifacts using sign-maven-plugin |
| `release-dummy` | Deploys to local `/tmp/` directory for testing |
| `release-judong` | Deploys to JUDO-NG Nexus (https://nexus.judo.technology) |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |
| `generate-github-asciidoc-diagrams` | Renders AsciiDoc diagrams to PNG using AsciidoctorJ |
| `update-source-code-license` | Updates EPL 2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Maven build definition with dependencies, plugins, and profiles |
| `.mvn/jvm.config` | JVM settings for Maven (heap 1024m-2048m, UTF-8 encoding) |
| `logback-test.xml` | Logback configuration for test execution |
| `.github/workflows/build.yml` | Main CI/CD pipeline (build, deploy, release) |
| `.github/workflows/release.yml` | Manual release trigger workflow |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use the included `./mvnw` wrapper)

**Optional:**
- SonarQube server for code quality analysis
- Access to JUDO-NG Nexus for snapshot deployment

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master` (latest released sources)
- **Versioning:** Semantic versioning, currently `1.0.3-SNAPSHOT`
- **Branch naming:** `feature/JNG-xxx_summary`, `bugfix/JNG-xxx_summary`, `support/JNG-xxx_summary`
- **CI/CD:** GitHub Actions (build, merge automation, release creation)

See [.github/CIFLOW.md](.github/CIFLOW.md) for the full branching and CI/CD documentation.

## Important Notes

1. **All commits must include a JIRA ticket number** (`JNG-xxx`) — this is enforced by convention
2. **This is a pure API library** — it defines contracts only, no implementations. Changes here affect all downstream JUDO-NG modules
3. **OSGi bundle** — exports `hu.blackbelt.judo.dispatcher.api*`; import version ranges are configured in `osgi-default-import` property
4. **Lombok** is used at compile time (provided scope) with delombok for Javadoc generation
5. **EPL 2.0 license headers** are required in all source files; use the `update-source-code-license` profile to update them
6. The `Dispatcher` exchange model uses well-known string keys (prefixed with `__`) defined as constants on the `Dispatcher` interface

## Related Documentation

- [README.md](README.md) — Project overview with API diagrams
- [CONTRIBUTING.md](CONTRIBUTING.md) — Contribution guide
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD and branching strategy
- [judo-community](https://github.com/BlackBeltTechnology/judo-community) — Parent ecosystem project

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a new file in
`src/` without a row, a new source directory in `src/` without an `AGENTS.md`, and a row that names a missing file.
Files in the repository root are not checked. With `--mode warn` in the workflow it only reports, with `--mode fail`
it fails the pull request. Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop`
(`origin/master` in a repository without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
