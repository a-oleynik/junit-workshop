# GitHub Copilot Instructions — JUnit Workshop

## Project overview
This is a **Java test-automation workshop** that demonstrates every major JUnit feature across JUnit 4, JUnit 5, and JUnit 6. It is a companion project to a tech talk comparing JUnit 6 with TestNG 7. **This branch targets JUnit 4 (4.13.2)**; the `master` branch targets JUnit 6 (6.2.0-M1).

## Tech stack
| Concern               | Library / Tool                                                       |
|-----------------------|----------------------------------------------------------------------|
| Language              | Java 17 (LTS)                                                        |
| Build                 | Maven 3.9.12 / Gradle 9.6.0 (Maven and Gradle Wrappers included)      |
| Test framework        | JUnit 4.13.2 (`junit:junit`)                                         |
| Parameterized tests   | JUnitParams 1.1.1 (`@JUnitParamsRunner`)                             |
| Data-provider bridge  | junit4-dataprovider 2.12 (TNG-style `@DataProvider`)                 |
| Fluent assertions     | AssertJ 3.27.7 (`SoftAssertions`, BDD style)                         |
| Matcher assertions    | Hamcrest 3.0                                                         |
| Custom runners        | junit-runners 1.3 (`ExecutionListenerRunner`)                        |
| Nested test support   | junit-hierarchicalcontextrunner 4.12.2 (`HierarchicalContextRunner`) |
| Retry on failure      | org.gradle.test-retry 1.6.5 (Gradle) / junit-runners 1.3 (JUnit 4)   |
| CSV parsing           | opencsv 5.12.0                                                       |
| Boilerplate reduction | Lombok 1.18.48 (`@Builder`, `@Data`)                                 |

## Source layout

`topics` contains examples of individual JUnit features; `scenarios` contains complete examples that combine several features and can be referenced by multiple articles. The Calculator scenario is in `scenarios/calculator` in both main and test sources.

The manual starting point is `src/main/java/…/scenarios/calculator/beforejunit/Main.java`; it uses the shared `Calculator` and leads into `CalculatorTest`.

```text
src/
├── main/java/com/oleynik/qa/workshop/junit/
│   ├── scenarios/
│   │   └── calculator/
│   │       ├── Calculator.java  # Addition and integer division
│   │       └── beforejunit/
│   │           └── Main.java    # Manual comparison before introducing JUnit
│   └── topics/
│       ├── annotations/         # DataSource, Retry, RetryConfiguration
│       ├── dataproviders/       # JUnitDataProvider
│       ├── listeners/           # ExecutionListener (RunListener)
│       ├── model/               # User, MyDoubleWrapper, MyServer, ShoppingCart
│       ├── rules/               # DBResourceRule, MonitorRule, retry rules, AssertAll
│       ├── runners/             # RetryRunner, ExecutionListenerRunner
│       ├── Factorial.java       # Production code for parameterized tests
│       └── Utils.java           # Helper used by timeout examples
└── test/
    ├── java/com/oleynik/qa/workshop/junit/
    │   ├── scenarios/
    │   │   └── calculator/
    │   │       ├── CalculatorTest.java
    │   │       └── CalculatorParameterizedTest.java
    │   └── topics/
    │       ├── general/         # Basic assertions, lifecycle, exceptions, timeouts, @Ignore
    │       ├── fixtures/        # ImplicitFixtureTest, InlineFixtureTest, SharedFixtureTest: fresh carts and shared catalog
    │       ├── asserts/         # ErrorCollector, AssertAll, AssertJ soft assertions
    │       ├── conditional/     # Assumptions via Assume
    │       ├── ddt/             # Parameterized, JUnitParams, DataProvider, Theories
    │       ├── nested/          # HierarchicalContextRunner
    │       ├── grouping/        # @Category usage
    │       │   └── categories/  # SmokeTests, RegressionTests marker interfaces
    │       ├── order/           # @FixMethodOrder, @OrderWith
    │       ├── rules/           # ExternalResource and TestWatcher examples
    │       ├── repeat/          # Retry runners, retry rules and repeat demos
    │       └── suites/
    │           ├── lifecycle/   # @ClassRule + ExternalResource
    │           ├── beforeclass/ # @BeforeClass / @AfterClass on the suite
    │           └── listener/    # JUnitCore + RunListener
    └── resources/
        └── numbers.csv         # Input data for DataProvider tests
```

## Naming conventions
- **Test classes** end with `Test` (e.g. `AssertTest`, `LifecycleTest`).
- **Suite-member classes** end with `Case` or `Scenario` — **never** `Test` or `Tests`. This prevents Maven Surefire and Gradle from discovering them independently and running them twice.
  - ✅ `SuiteLifecycleFirstCase`, `SuiteLifecycleSecondCase`
  - ❌ `SuiteLifecycleFirstTest`
- **Category marker interfaces** live in the `topics/grouping/categories/` package (`SmokeTests`, `RegressionTests`).
- **Rule classes** live in `src/main/…/topics/rules/` — not in the test source tree.
- **Runner classes** live in `src/main/…/topics/runners/`.
- **Listener classes** live in `src/main/…/topics/listeners/`.

## Coding conventions
- Java 17 language level; no preview features.
- Lombok is available — use `@Data`, `@Builder`, `@AllArgsConstructor`, `@NoArgsConstructor` to reduce boilerplate in model classes.
- Use `@org.junit.Test` — this is JUnit 4; `@org.junit.jupiter.api.Test` does not exist here.
- Use `@Before` / `@After` / `@BeforeClass` / `@AfterClass` for lifecycle methods.
- Use `@Ignore` to skip tests (not `@Disabled` — that is JUnit 5/6).
- Use `@Category(SmokeTests.class)` for grouping (not `@Tag` — that is JUnit 5/6).
- Use `@FixMethodOrder(MethodSorters.NAME_ASCENDING)` for execution order (not `@TestMethodOrder`).
- For exception testing, prefer `assertThrows` (added in JUnit 4.13) — `@Test(expected = ...)` is also valid here and demonstrated in `ExceptionTest`.
- For timeouts, use `@Test(timeout = ms)` — there is no `@Timeout` annotation in JUnit 4.
- Prefer **AssertJ** for fluent assertions in new tests; use `SoftAssertions` or `BDDSoftAssertions` when multiple assertions should all be evaluated before reporting failures.
- Use **Hamcrest** (`assertThat` + matchers) only in `HamcrestTest` or where matcher-based style is explicitly being demonstrated.
- Keep test method names in `snake_case` (e.g. `assert_equals_multiplication_test`).

## Rule / runner patterns
- **`@Rule`** — method-level lifecycle; apply to a `public` non-static field annotated `@Rule`.
- **`@ClassRule`** — class-level lifecycle (like `@BeforeClass`/`@AfterClass`); apply to a `public static` field.
- **Custom runners** — use `@RunWith(MyRunner.class)` to swap the test runner. Cannot combine multiple runners without a wrapper.
- Rule implementations extend `ExternalResource`, `TestWatcher`, `TestRule`, etc. Place them in `src/main/…/topics/rules/`.

## Suite lifecycle patterns
JUnit 4 has **no native `@BeforeSuite` / `@AfterSuite`** annotations. Three approaches are demonstrated:

1. **`@ClassRule` + `ExternalResource`** (see `BeforeAfterSuite`): apply a static `@ClassRule` of type `ExternalResource` on the suite class — `before()` runs once before the suite, `after()` once after.
2. **`@BeforeClass` / `@AfterClass` on suite class** (see `BeforeClassSuite`): static methods on the `@RunWith(Suite.class)` class are called before/after the entire suite.
3. **`JUnitCore` + `RunListener`** (see `JUnitCoreRunnerTest`): programmatic execution with a `RunListener` scoped to the selected `core.run(...)` call.

## CI / CD
- Workflow file: `.github/workflows/maven.yml`
- Triggered **manually only** via `workflow_dispatch` (Actions → Run workflow on GitHub)
- Input: `groups` (optional) — category filter for the by-category job; must be a fully-qualified class name (e.g. `com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests`)
- Two jobs:
  - `regression` — always runs all tests: `./mvnw -B clean site`
  - `by-tag` — runs only when `groups` is provided: `./mvnw -B clean site -Dgroups={groups}`
- Each job uploads `target/site/` as `surefire-report[-{tag}]` and `target/surefire-reports/` as `junit-xml-results[-{tag}]`, both with 14-day retention and `if: always()`
- Do **not** change the build command from `site` to `test` — the artifact upload depends on the site report being generated

## Maven commands (quick reference)
```bash
./mvnw clean test                          # run all tests
./mvnw clean test -Dtest=AssertTest        # run one class
./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests  # run by category
./mvnw clean test -P smoke                 # run via Maven profile (smoke or regression)
./mvnw clean test -P regression            # run the regression profile
./mvnw test -P autodetect-listener-demo     # register a JUnit 4 listener through Surefire
./mvnw clean surefire-report:report        # generate HTML report
./mvnw clean site                          # full Maven site
```

## Gradle commands (quick reference)
```bash
./gradlew clean test                       # run all tests
./gradlew clean test --tests "*AssertTest" # run one class
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests # run by category
./gradlew clean smokeTest                  # run via dedicated Gradle task
./gradlew clean regressionTest             # run the regression task
./gradlew autodetectListenerDemoTest        # observe execution with a Gradle TestListener
./gradlew clean test                       # generate HTML report (build/reports/tests/test/index.html)
```

## Important constraints
- Validate affected workshop examples with both Maven and Gradle wrappers; follow the validation policy below.
- Do **not** rename `*Case` classes to `*Test` — it will cause double-execution via Surefire and Gradle.
- Do **not** use JUnit 5/6 annotations (`@ExtendWith`, `@BeforeEach`, `@AfterEach`, `@Disabled`, `@Tag`) — they are not on the classpath in this branch.
- Dependency versions are declared explicitly in `pom.xml` and `build.gradle` — there is no `junit-bom` in this branch.

## Documentation organization

- Article companions belong in `docs/articles/`; the JUnit 4 adaptation is `docs/articles/junit-6-from-scratch.md`.
- Detailed explanations of README topics belong in `docs/guides/`.
- Keep README learning paths focused on the goal, source examples, and commands; link guides for implementation details.
- In these nested documents, use `../../` for links to README, source files, and build files at repository root.
- `junit-lifecycle.md` covers suite-scoped resources and explicit JUnitCore runs; `extension-and-listener-registration.md` distinguishes Surefire RunListener events from Gradle TestListener events.
- Do not describe externally registered listener callbacks as a single resource setup/teardown pair for the entire build or JVM.

## Validation with Maven and Gradle

- Every workshop example must work with both Maven and Gradle. Keep corresponding commands in README and guides synchronized.
- Use the pinned wrappers: Maven 3.9.12 and Gradle 9.6.0. On Unix use `./mvnw` and `./gradlew`; on Windows use `mvnw.cmd` and `gradlew.bat`.
- For Java or test changes, run the affected examples with both wrappers. A successful Maven run alone does not establish Gradle compatibility, or vice versa.
- For dependency changes or shared build/test configuration changes, run the full test suite with both wrappers.
- For documentation-only changes, check relative links, heading anchors, and consistency with the actual source/build files. If runnable commands are added or changed, execute the corresponding commands for both build tools.
- Check actual test counts, callback output, and reports when these are part of the example; build success alone is not sufficient.
- Report Maven and Gradle validation separately, including commands run, results, and any verification that could not be completed.
- The current GitHub Actions workflow runs Maven only. It does not replace local Gradle validation.
