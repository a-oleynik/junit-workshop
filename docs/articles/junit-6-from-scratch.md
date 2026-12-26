<a id="top"></a>

# JUnit 6 from Scratch — Article Learning Path (JUnit 4 adaptation)

[⬅ Back to README](../../README.md)

Companion learning path for **[JUnit 6 from Scratch: What a Test Framework Actually Does](https://medium.com/@andrei.oleynik/junit-6-from-scratch-6d4be3f04974)**
(`JUnit_6_from_scratch`). The article uses JUnit 6 on the `master` branch.
This branch adapts its examples to **JUnit 4.13.2**, keeping the article's chapter
order from manual checks and test discovery onward. The mapping identifies the
JUnit 4 APIs to use at each step.

The article uses Calculator as its running example. Revisit `CalculatorTest` as
you read: this branch's completed example uses `org.junit.Test`, `@Before`, and
`org.junit.Assert`. JUnit 4 has no Jupiter `assertAll()`; for grouped failures,
see the [ErrorCollector example](../../src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertErrorCollectorTest.java)
or the optional assertion libraries in [Advanced Learning Path](../../README.md#-advanced-learning-path).

## Article-to-code mapping

| Article chapter                         | JUnit 4 code or configuration                                                                                                                                                                                                       | What to learn                                                                                                                                                                                                                                                                                                      |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. Before JUnit                         | [Main](../../src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/beforejunit/Main.java) / [Calculator](../../src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/Calculator.java)                         | Compare expected and actual values in `main()`, then consider how to find and run more checks automatically.                                                                                                                                                                                                       |
| 2. Test discovery and the first `@Test` | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java)                                                                                                                        | Start with `should_add_two_positive_numbers`; JUnit discovers public methods annotated with `org.junit.Test`.                                                                                                                                                                                                      |
| 3. Assertions                           | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) / [AssertTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/general/AssertTest.java)                       | Use `org.junit.Assert` assertions to turn an expected result into a test outcome.                                                                                                                                                                                                                                  |
| 4. Lifecycle and fixtures               | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) / [LifecycleTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/general/LifecycleTest.java)                 | Create a fresh Calculator in `@Before`; explore `@After`, `@BeforeClass`, and `@AfterClass`.                                                                                                                                                                                                                       |
| 4. Fixture setup examples               | [InlineFixtureTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/InlineFixtureTest.java) / [ImplicitFixtureTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/ImplicitFixtureTest.java)   | Compare the same shopping-cart scenarios with setup inside each test or in `@Before`. Both use a fresh fixture; only the setup location differs.                                                                                                                                                                   |
| 5. Reporting                            | [Reporting commands](#reporting) / [README report commands](../../README.md#generate-an-html-test-report)                                                                                                                           | Inspect results beyond console output, including HTML reports.                                                                                                                                                                                                                                                     |
| 6. We have just invented xUnit          | Revisit [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) and the report from chapter 5                                                                                  | Connect discovery, execution, assertions, fixtures, and reporting before moving to parameterized tests.                                                                                                                                                                                                            |
| 7. Parameterized tests                  | [CalculatorParameterizedTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorParameterizedTest.java)                                                                                              | Run seven input rows with `@RunWith(Parameterized.class)`, `@Parameterized.Parameters`, and constructor injection.                                                                                                                                                                                                 |
| 8.1. Tags → categories                  | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) / [article category commands](#categories)                                                                             | Select tests with `@Category(SmokeTests.class)` and `@Category(RegressionTests.class)`, adapting the article's tags.                                                                                                                                                                                               |
| 8.2. Disabled tests → ignored tests     | [IgnoringTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/general/IgnoringTest.java)                                                                                                                                  | Temporarily skip a test with `@Ignore`.                                                                                                                                                                                                                                                                            |
| 8.3. Assumptions                        | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) / [assumptions example](#assumptions)                                                                                  | Use `org.junit.Assume` to run tests only when their preconditions hold.                                                                                                                                                                                                                                            |
| 9.1. Exceptions                         | [CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java) / [ExceptionTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/general/ExceptionTest.java)                 | Use `org.junit.Assert.assertThrows` (JUnit 4.13+), starting with division by zero; compare with `@Test(expected = ...)`.                                                                                                                                                                                           |
| 9.2. Timeouts                           | [TimeoutTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/general/TimeoutTest.java)                                                                                                                                    | Explore `@Test(timeout = ...)` in milliseconds; test methods run on a different thread from `@Before` / `@After`, which can affect `ThreadLocal` context.                                                                                                                                                          |
| 10. Execution order                     | [FixMethodOrderTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/order/FixMethodOrderTest.java) / [ExecutionOrderWithTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/order/ExecutionOrderWithTest.java) | Inspect `@FixMethodOrder` and JUnit 4.13's `@OrderWith`; keep independent tests as the default design.                                                                                                                                                                                                             |
| 11. Parallel execution                  | [pom.xml](../../pom.xml) / [build.gradle](../../build.gradle) / [parallel execution notes](../../README.md#advanced-11-parallel-test-execution)                                                                                              | Classes run in parallel and methods within each ordinary class remain sequential by default: Maven uses `parallel=classes` and `threadCount=3`, with a commented `junit.vintage.*` alternative; Gradle uses `maxParallelForks = 3` to run classes in separate JVMs. Jupiter parallel properties do not apply here. |
| 12. Running JUnit with build tools      | [Quick Start](../../README.md#-quick-start) / [Command Examples](../../README.md#-command-examples)                                                                                                                                 | Run classes, methods, or categories with your chosen build tool; inspect how the build discovers tests.                                                                                                                                                                                                            |
| 13. Extensions → Rules                  | [LoggingRuleTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/rules/basic/LoggingRuleTest.java) / [LoggingRule](../../src/main/java/com/oleynik/qa/workshop/junit/topics/rules/basic/LoggingRule.java)                 | Register a public `@Rule` field and use `TestWatcher.starting(Description)` to log the test name before the test body.                                                                                                                                                                                             |
| 14. Recap: JUnit and xUnit              | Revisit the Calculator walkthrough below and the mapping above                                                                                                                                                                      | Explain which responsibilities belong to your test code and which belong to the framework.                                                                                                                                                                                                                         |

Chapter 13 introduces `LoggingExtension` with `@ExtendWith` in the JUnit 6 article.
This branch adapts that idea to JUnit 4 with `LoggingRule`: a `TestWatcher` that
logs the test name in `starting(Description)`, registered as a public `@Rule`
field. For additional resource management and outcome observation examples,
continue with [advanced rules](../../README.md#advanced-7-rules).

For the appendix on a minimal project, use this branch's [Quick Start](../../README.md#-quick-start),
[pom.xml](../../pom.xml), and [build.gradle](../../build.gradle). For chapter 11 on parallel execution, follow the
JUnit 4 [parallel execution notes](../../README.md#advanced-11-parallel-test-execution).

The broader [Beginner Learning Path](../../README.md#-beginner-learning-path)
remains available for the workshop, including nested contexts through
`HierarchicalContextRunner`. Explore Hamcrest and AssertJ separately in
[Advanced Learning Path](../../README.md#-advanced-learning-path).

## Parallel execution

Chapter 11 runs classes in parallel and methods within each class sequentially.
This branch uses the same default execution pattern with JUnit 4 mechanisms:

- **Maven:** [pom.xml](../../pom.xml) sets `parallel=classes` and `threadCount=3`.
  Surefire 3.6.1 maps these options to the Vintage engine. Its commented alternative
  sets `junit.vintage.execution.parallel.classes=true` and
  `junit.vintage.execution.parallel.methods=false`.
- **Gradle:** [build.gradle](../../build.gradle) uses `useJUnit` and
  `maxParallelForks = 3` to run classes in separate JVMs. This does not parallelize
  methods within a class; a custom runner may introduce its own concurrency.

The article's `junit.jupiter.*` properties do not configure JUnit 4 tests.
There is no shared `junit-platform.properties` in this branch because Gradle's
native JUnit 4 runner does not read Vintage settings. Direct IDE runs do not
inherit build-tool defaults unless execution is delegated to Maven or Gradle.
See the [JUnit 4 parallel execution notes](../../README.md#advanced-11-parallel-test-execution),
including the [advanced method-parallel options](../../README.md#advanced-parallel-classes-and-methods).

## Reporting

Run commands from the repository root. Choose Maven or Gradle and follow that
build tool's commands throughout the walkthrough; each pair below is an alternative.
At chapter 5, run `CalculatorTest` and inspect its report.

**Maven — HTML test report**

```bash
# Linux / macOS
./mvnw clean surefire-report:report -Dtest=CalculatorTest
```

```powershell
# Windows PowerShell
.\mvnw.cmd clean surefire-report:report "-Dtest=CalculatorTest"
```

Open `target/reports/surefire.html` after a successful build.

**Gradle — test report**

```bash
# Linux / macOS
./gradlew clean test --tests "*CalculatorTest"
```

```powershell
# Windows PowerShell
.\gradlew.bat clean test --tests "*CalculatorTest"
```

Open `build/reports/tests/test/index.html` after a successful build. Gradle's `test`
task generates the HTML report automatically. The XML results are in
`build/test-results/test/`.

Read the test names, counts, and outcomes, then continue to the xUnit recap and
parameterized tests.

To generate a report for the full workshop instead of only `CalculatorTest`,
run `./mvnw clean surefire-report:report` or `./gradlew clean test`.
See the [README report commands and output paths](../../README.md#generate-an-html-test-report).

## Categories

Chapter 8.1 uses tags in JUnit 6. JUnit 4 adapts tags using `@Category` with marker
interfaces. In
[CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java),
`should_add_two_positive_numbers` matches the article's example:

```java
@Test
@Category(SmokeTests.class)
public void should_add_two_positive_numbers() {
    assertEquals(5, calculator.add(2, 3));
}
```

`should_add_zero` uses `@Category(RegressionTests.class)`. Categories label tests for
filtering; they do not disable them when running without a category filter.

Run the article's smoke example from the repository root with your chosen build tool:

**Maven**

```bash
# Linux / macOS
./mvnw test -Dtest=CalculatorTest -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests
```

```powershell
# Windows PowerShell
.\mvnw.cmd test "-Dtest=CalculatorTest" "-Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests"
```

**Gradle**

```bash
# Linux / macOS
./gradlew test --tests "*CalculatorTest" -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests
```

```powershell
# Windows PowerShell
.\gradlew.bat test --tests "*CalculatorTest" "-DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests"
```

Expect one test: `should_add_two_positive_numbers`. Replace `SmokeTests` with `RegressionTests`
to run only `should_add_zero`. The class filter keeps these commands focused on the
article example.

For the workshop's grouping approach across multiple tests, see
[CategoriesTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/CategoriesTest.java):
it uses `@Category` with the `SmokeTests` and `RegressionTests` marker interfaces, including
combining multiple categories on a single test method. You can also run categories
via Maven profiles (`-P smoke` / `-P regression`) or dedicated Gradle tasks
(`smokeTest` / `regressionTest`).

## Assumptions

Chapter 8.3 starts with one runtime precondition. In
[CalculatorTest](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java):

```java
@Test
public void should_add_when_external_service_is_configured() {
    assumeTrue(System.getenv("EXTERNAL_SERVICE_URL") != null);

    assertEquals(5, calculator.add(2, 3));
}
```

`assumeTrue` is imported from `org.junit.Assume`. The environment
check matches the article; the local Calculator assertion makes the example
runnable without contacting an external service.

When `EXTERNAL_SERVICE_URL` is absent, JUnit aborts this test before the assertion;
build reports show it as skipped, not failed. When the variable is set, execution
continues to the assertion. To try both outcomes, run `CalculatorTest` with the
variable unset, then set it to an example value such as `https://example.invalid`
and rerun. With Gradle, add `--rerun-tasks` after changing the environment so the
test executes again even if its compiled sources are unchanged.

Additional workshop example:

- [AssumeTest](../../src/test/java/com/oleynik/qa/workshop/junit/topics/conditional/AssumeTest.java) — JUnit 4 assumptions in `@Before` and test methods, using `Assume.assumeTrue()` and `Assume.assumeThat()`.

<a id="calculator-walkthrough"></a>

## Calculator walkthrough

Source links are relative to this document; run all commands from the repository root.

This branch adapts the Calculator example from the article to JUnit 4.13.2. Follow it from a manual `main()` check to JUnit tests.
The Calculator and test classes use the `com.oleynik.qa.workshop.junit.scenarios.calculator`
package; the manual entry point uses its `beforejunit` subpackage and the same Calculator.

| Step                               | Code                                                                                                                                        | What to look for                                                                                            |
|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| 1. The code under test             | [Calculator.java](../../src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/Calculator.java)                                   | `add()` and integer `divide()`                                                                              |
| 2. Start with a manual check       | [beforejunit/Main.java](../../src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/beforejunit/Main.java)                       | Expected and actual values, then `expected == actual`                                                       |
| 3. Tests, assertions and lifecycle | [CalculatorTest.java](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java)                           | `org.junit.Test`, `@Before`, `assertEquals` and `assertThrows` for division by zero                         |
| 4. One scenario, multiple inputs   | [CalculatorParameterizedTest.java](../../src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorParameterizedTest.java) | `@RunWith(Parameterized.class)`, `@Parameterized.Parameters` and constructor injection for seven input rows |

Run the manual example from the repository root:

**Maven**

```bash
# Linux / macOS
./mvnw compile
java -cp target/classes com.oleynik.qa.workshop.junit.scenarios.calculator.beforejunit.Main
```

```powershell
# Windows PowerShell
.\mvnw.cmd compile
java -cp target/classes com.oleynik.qa.workshop.junit.scenarios.calculator.beforejunit.Main
```

**Gradle**

```bash
# Linux / macOS
./gradlew classes
java -cp build/classes/java/main com.oleynik.qa.workshop.junit.scenarios.calculator.beforejunit.Main
```

```powershell
# Windows PowerShell
.\gradlew.bat classes
java -cp build/classes/java/main com.oleynik.qa.workshop.junit.scenarios.calculator.beforejunit.Main
```

Expected output (either build tool):

```text
Expected: 5
Actual:   5
true
```

Continue with `CalculatorTest`: `assertEquals` checks the expected result, JUnit runs
the `@Test` methods automatically, and `@Before` creates a fresh Calculator for
each test. `assertThrows` verifies division by zero. The parameterized test then runs
the addition check with seven input rows. `@Parameterized.Parameters(name = "{index}: {0} + {1} = {2}")`
labels each row with its inputs and expected sum, for example
`should_add_numbers[0: 2 + 3 = 5]`. In JUnit 4, `{index}` starts at 0;
`{0}`, `{1}`, and `{2}` refer to the arguments supplied by the data method.

Run these two test classes from the repository root:

**Maven**

```bash
# Linux / macOS
./mvnw test -Dtest=CalculatorTest,CalculatorParameterizedTest
```

```powershell
# Windows PowerShell
.\mvnw.cmd test "-Dtest=CalculatorTest,CalculatorParameterizedTest"
```

**Gradle**

```bash
# Linux / macOS
./gradlew test --tests "*CalculatorTest" --tests "*CalculatorParameterizedTest"
```

```powershell
# Windows PowerShell
.\gradlew.bat test --tests "*CalculatorTest" --tests "*CalculatorParameterizedTest"
```

The Gradle HTML report at `build/reports/tests/test/index.html` now covers both
selected classes.

Expect eleven test invocations: four regular tests and seven parameterized invocations.
With `EXTERNAL_SERVICE_URL` unset, ten pass and the assumptions example is skipped.
With it set, all eleven pass. For individual JUnit features, continue with the [Feature Map](../../README.md#-feature-map)
and the [beginner learning path](../../README.md#-beginner-learning-path).

[⬆ Back to top](#top) · [⬅ Back to README](../../README.md)

---
