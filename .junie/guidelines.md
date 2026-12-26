# Junie Guidelines — JUnit Workshop

## Project purpose
A hands-on Java workshop demonstrating the full JUnit feature set across JUnit 4, JUnit 5, and JUnit 6. Used as companion material for a tech talk comparing JUnit 6 with TestNG 7. **This branch targets JUnit 4 (4.13.2)**; the `master` branch targets JUnit 6 (6.2.0-M1).

## Stack
- **Java 17** — language level, no preview features
- **Maven 3.9.12** and **Gradle 9.6.0** with bundled wrappers (`mvnw` / `mvnw.cmd`, `gradlew` / `gradlew.bat`)
- **JUnit 4.13.2** — `junit:junit` artifact; all dependency versions are explicit (no BOM)
- **JUnitParams 1.1.1** — `@JUnitParamsRunner` + `@Parameters` for parameterized tests
- **junit4-dataprovider 2.12** — TNG-style `@DataProvider` for JUnit 4
- **junit-runners 1.3** — `ExecutionListenerRunner` custom runner
- **junit-hierarchicalcontextrunner 4.12.2** — `HierarchicalContextRunner` for nested tests
- **org.gradle.test-retry 1.6.5** — Gradle plugin for test retries
- **AssertJ 3.27.7** — fluent assertions, `SoftAssertions`, `BDDSoftAssertions`
- **Hamcrest 3.0** — matcher-based assertions
- **Lombok 1.18.48** — `@Data`, `@Builder` for model classes
- **opencsv 5.12.0** — CSV file parsing for data-driven tests

## Directory structure

`topics` contains examples of individual JUnit features; `scenarios` contains complete examples that combine several features and can be referenced by multiple articles. The Calculator scenario is in `scenarios/calculator` in both main and test sources.

The manual starting point is `src/main/java/…/scenarios/calculator/beforejunit/Main.java`; it uses the shared `Calculator` and leads into `CalculatorTest`.

```text
build.gradle             # Gradle build configuration
settings.gradle          # Gradle project name
gradlew / gradlew.bat    # Gradle Wrapper scripts
pom.xml                  # Maven build configuration
mvnw / mvnw.cmd          # Maven Wrapper scripts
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

## Naming rules — follow exactly
| Type               | Suffix                  | Example                         |
|--------------------|-------------------------|---------------------------------|
| Regular test class | `Test`                  | `AssertTest`, `LifecycleTest`   |
| Suite member class | `Case` or `Scenario`    | `SuiteLifecycleFirstCase`       |
| Category marker    | interface name (plural) | `SmokeTests`, `RegressionTests` |

> ⚠️ **Never** name suite member classes `*Test` or `*Tests`. Maven Surefire and Gradle auto-discover them and would run them twice (standalone + via suite).

## Code style
- Test method names use `snake_case`: `assert_equals_multiplication_test`
- Use `@Data` / `@Builder` (Lombok) in model classes to minimise boilerplate
- Prefer **AssertJ** for assertions in new test classes
- Use `SoftAssertions` or `BDDSoftAssertions` when all failures in a block should be collected before reporting
- Use `assertThrows` for exception testing (preferred in JUnit 4.13+); `@Test(expected = ...)` is also valid and demonstrated
- Use `@Test(timeout = ms)` for time-limited tests — there is no `@Timeout` annotation in JUnit 4
- Do **not** use JUnit 5/6 annotations — `@BeforeEach`, `@AfterEach`, `@Disabled`, `@Tag`, `@ExtendWith` are not on the classpath

## JUnit 4 annotation cheat sheet
| Purpose                     | JUnit 4                   | JUnit 5/6 equivalent                 |
|-----------------------------|---------------------------|--------------------------------------|
| Mark a test                 | `@Test` (`org.junit`)     | `@Test` (`org.junit.jupiter.api`)    |
| Before each test            | `@Before`                 | `@BeforeEach`                        |
| After each test             | `@After`                  | `@AfterEach`                         |
| Before all tests in class   | `@BeforeClass` (static)   | `@BeforeAll` (static)                |
| After all tests in class    | `@AfterClass` (static)    | `@AfterAll` (static)                 |
| Skip a test                 | `@Ignore`                 | `@Disabled`                          |
| Categorise / tag            | `@Category(Marker.class)` | `@Tag("name")`                       |
| Method-level lifecycle hook | `@Rule`                   | `@ExtendWith` / `@RegisterExtension` |
| Class-level lifecycle hook  | `@ClassRule` (static)     | `@ExtendWith` / `@RegisterExtension` |
| Execution order             | `@FixMethodOrder`         | `@TestMethodOrder`                   |
| Custom runner               | `@RunWith`                | `@ExtendWith`                        |

## Rule / runner placement
- Rule **implementations** go in `src/main/…/topics/rules/`
- Runner **implementations** go in `src/main/…/topics/runners/`
- Listener **implementations** go in `src/main/…/topics/listeners/`
- Tests that *use* rules go in `src/test/…/topics/rules/`

## Suite lifecycle — three patterns
JUnit 4 has no native `@BeforeSuite` / `@AfterSuite`. Three approaches are demonstrated:
1. **`@ClassRule` + `ExternalResource`** (`BeforeAfterSuite`): static `@ClassRule` field on the suite class; `before()` / `after()` wrap the entire suite.
2. **`@BeforeClass` / `@AfterClass`** (`BeforeClassSuite`): static methods on the `@RunWith(Suite.class)` class run before/after the whole suite.
3. **`JUnitCore` + `RunListener`** (`JUnitCoreRunnerTest`): programmatic execution with listener callbacks scoped to the selected `core.run(...)` call.

## CI / CD

- Run **JUnit regression** manually for all tests, or **JUnit by category** with the fully qualified category marker interface name in `groups` (for example `com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests`).
- Both call `.github/workflows/maven-tests.yml`. Keep the test step and the Maven site step separate so failures propagate and the HTML report uses the same Surefire results.
- Upload available HTML (`surefire-report`) and XML (`junit-xml-results`) artifacts even on failure. Retain them for 14 days.
- **Pull request compilation** runs `./mvnw -B clean test-compile` on `pull_request` and `merge_group` events. See the [CI / CD section in README](../README.md#-ci--cd) for the workflow files and commands.

## Maven quick reference
```bash
./mvnw clean test                          # all tests
./mvnw clean test -Dtest=ClassName         # single class
./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests  # by category
./mvnw clean test -P smoke                 # by Maven profile (smoke or regression)
./mvnw clean surefire-report:report        # HTML report
./mvnw clean site                          # full Maven site
```

## Gradle quick reference
```bash
./gradlew clean test                       # all tests
./gradlew clean test --tests "*ClassName"  # single class
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests # by category
./gradlew clean smokeTest                  # by dedicated Gradle task (smokeTest or regressionTest)
./gradlew clean test                       # HTML report (build/reports/tests/test/index.html)
```

## What NOT to do
- Do not consider a change validated until the required Maven and Gradle checks have both been completed; report any missing verification
- Do not use Jupiter annotations (`@BeforeEach`, `@AfterEach`, `@Disabled`, `@Tag`, `@ExtendWith`) — not on the classpath
- Do not add a `junit-bom` — all dependency versions are managed explicitly in `pom.xml` and `build.gradle`
- Do not rename `*Case` suite members to `*Test`
- Do not use `@RunWith(Suite.class)` member classes named `*Test` — Surefire and Gradle will run them twice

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
- The GitHub Actions workflows use Maven. Validate Gradle locally with the wrapper.
