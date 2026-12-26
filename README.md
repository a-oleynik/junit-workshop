# JUnit 6, JUnit 5 & JUnit 4 — Java Tutorials, Examples & Workshops

[![Java CI with Maven](https://github.com/a-oleynik/junit-workshop/actions/workflows/maven.yml/badge.svg)](https://github.com/a-oleynik/junit-workshop/actions/workflows/maven.yml)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Maven](https://img.shields.io/badge/Maven-3.9+-blue.svg)](https://maven.apache.org/)
[![Gradle](https://img.shields.io/badge/Gradle-9.6.0-02303A.svg)](https://gradle.org/)
[![JUnit](https://img.shields.io/badge/JUnit-4.13.2-green.svg)](https://junit.org/junit4/)
[![AssertJ](https://img.shields.io/badge/AssertJ-3.27.7-yellowgreen.svg)](https://assertj.github.io/doc/)
[![Hamcrest](https://img.shields.io/badge/Hamcrest-3.0-yellowgreen.svg)](https://hamcrest.org/)
[![Lombok](https://img.shields.io/badge/Lombok-1.18.48-red.svg)](https://projectlombok.org/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

> **Current branch: JUnit 4.13.2 (`junit-4.13.2`)**. For other versions, see [Branches](#-branches).

A hands-on Java testing workshop with runnable examples for **JUnit 6, JUnit 5, and JUnit 4.**

Learn JUnit from scratch, explore advanced features, and compare JUnit with TestNG. Includes Maven and Gradle support, step-by-step learning paths, and practical examples for articles, workshops, tech talks, and self-study.

> Originally created as companion code for the IT Talk **"JUnit 4 vs TestNG 6"**.
>
> Previous edition: [TestNG vs. JUnit 4 slides](https://www.slideshare.net/oleynikandrey/it-talk-testng-6-vs-junit-4/) · [TestNG vs. JUnit 4 webinar](https://youtu.be/3C-Nu5mkyOQ?t=3207)
>
> **Related projects:**
> - 🧪 [TestNG Workshop](https://github.com/a-oleynik/testng-workshop) — companion TestNG examples to compare side-by-side with this repo
> - 🌐 [Selenium Example (JUnit 6 branch)](https://github.com/a-oleynik/selenium-example/tree/junit6) — real-world Selenium WebDriver framework built on top of JUnit 6

---

## 📋 Table of Contents

- [Why this repository?](#-why-this-repository)
- [Who Is This For?](#-who-is-this-for)
- [Branches](#-branches)
- [Quick Start](#-quick-start)
- [Prerequisites](#-prerequisites)
- [Project Structure](#-project-structure)
- [Feature Map](#-feature-map)
- [Article Companions](#-article-companions)
- [Beginner Learning Path](#-beginner-learning-path)
- [Advanced Learning Path](#-advanced-learning-path)
- [Command Examples](#-command-examples)
- [Supported Versions](#-supported-versions)
- [CI / CD](#-ci--cd)
- [AI Assistant Support](#-ai-assistant-support)
- [Additional Resources](#-additional-resources)
- [Useful Links](#-useful-links)
- [Found it useful?](#-found-it-useful)
- [License](#-license)

---

## 🤔 Why this repository?

JUnit 4 is more than `@Test`, assertions, and lifecycle annotations.

This branch covers fundamental and advanced JUnit 4 features with practical, runnable Java examples you can clone, execute, and adapt to your own projects.

Use this repository if you want to:

- **learn JUnit 4 from scratch** with a structured, step-by-step learning path
- **understand the differences between JUnit 4, JUnit 5, and JUnit 6** — compare the examples across the corresponding branches to see what changed and why
- **explore runnable examples** that demonstrate JUnit 4 features in practice
- **work with Maven and Gradle** — run examples, filter tests, and generate reports using either build tool
- **master advanced features** — rules (`ExternalResource`, `TestWatcher`), custom runners, retry strategies, parallel execution, categories, and parameterized tests
- **study automated testing patterns in Java** — soft assertions, data-driven tests, conditional execution, and more
- **understand suite orchestration** — `@RunWith(Suite.class)`, `@Suite.SuiteClasses`, suite setup and cleanup with `@BeforeClass` / `@AfterClass` or `@ClassRule`, and programmatic execution with `JUnitCore` and `RunListener`
- **compare JUnit and TestNG** patterns and idioms side-by-side with the companion [TestNG Workshop](https://github.com/a-oleynik/testng-workshop)
- **use it as material** for workshops, tech talks, onboarding sessions, and self-study

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 👥 Who Is This For?

| Audience                                                | What you will get                                                   |
|---------------------------------------------------------|---------------------------------------------------------------------|
| **QA engineers** new to JUnit 4                         | A guided tour of every major JUnit 4 feature with runnable examples |
| **Java developers** migrating from JUnit 4 to JUnit 5/6 | Clear view of what changes and what stays the same                  |
| **Developers** comparing JUnit 4 with TestNG            | Side-by-side comparison of patterns and idioms                      |
| **Workshop facilitators**                               | A ready-made project you can hand to attendees                      |

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🌿 Branches

This repository contains examples for multiple JUnit versions, each on its own branch:

| Branch                                                                          | JUnit version        | Description                                                               |
|---------------------------------------------------------------------------------|----------------------|---------------------------------------------------------------------------|
| [`master`](https://github.com/a-oleynik/junit-workshop/tree/master)             | **JUnit 6** (6.2.0-M1)  | Latest JUnit 6 features                                                   |
| [`junit-5.14.5`](https://github.com/a-oleynik/junit-workshop/tree/junit-5.14.5) | **JUnit 5** (5.14.5) | Stable JUnit 5 examples — the most widely used version                    |
| [`junit-4.13.2`](https://github.com/a-oleynik/junit-workshop/tree/junit-4.13.2) | **JUnit 4** (4.13.2) | Current branch — legacy JUnit 4 examples — useful for migration reference |

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🚀 Quick Start

> ℹ️ **Choose Your Build Tool:**  
> This project supports both **Maven** and **Gradle** independently. Choose the tool you prefer (or use the included wrappers) and consistently use its corresponding commands:
> - **Maven:** use `./mvnw` (Linux/macOS) or `.\mvnw.cmd` (Windows)
> - **Gradle:** use `./gradlew` (Linux/macOS) or `.\gradlew.bat` (Windows)

```bash
git clone --branch junit-4.13.2 https://github.com/a-oleynik/junit-workshop.git
cd junit-workshop

# Maven
./mvnw clean test

# Gradle
./gradlew clean test
```

### Import into an IDE

The same checkout can be imported as either build system:

- **Maven project:** open or import `pom.xml`
- **Gradle project:** open or import `settings.gradle` / `build.gradle`

In IntelliJ IDEA, open the repository folder and choose the build model you want when the IDE detects both Maven and
Gradle. Do not link both models at the same time: select one build system for the current IDE project.

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 📦 Prerequisites

> 💡 **Need help setting up your environment?**  
> Check the comprehensive [Java, Maven & Gradle Setup Guide (Windows, macOS, Ubuntu)](https://medium.com/@andrei.oleynik/how-to-install-and-set-up-java-on-windows-macos-and-ubuntu-jdk-maven-and-gradle-728a732dd123) covering JDK installation, `JAVA_HOME` configuration, build tools setup, and troubleshooting.

| Tool              | Minimum version    | Notes                                           |
|-------------------|--------------------|-------------------------------------------------|
| **JDK**           | 17 LTS             | Required by both build configurations           |
| **Maven**         | 3.9+ *(optional)*  | The included Maven Wrapper can be used instead  |
| **Gradle**        | 9.6.0 *(optional)* | The included Gradle Wrapper can be used instead |
| **Git**           | 2.x+ *(optional)*  | For cloning and managing repository revisions   |
| **IDE**           | Any                | IntelliJ IDEA is recommended                    |
| **Lombok plugin** | Latest             | IntelliJ: *Settings → Plugins → Lombok*         |

The repository includes both wrappers. On the first run, the wrapper downloads the build-tool version pinned by the project. From the repository root, choose the Maven or Gradle command for your shell to run all workshop tests.

**Bash (Linux, macOS, or Git Bash on Windows)**

```bash
./mvnw clean test
./gradlew clean test
```

**Windows Command Prompt**

```bat
mvnw.cmd clean test
gradlew.bat clean test
```

**Windows PowerShell**

```powershell
.\mvnw.cmd clean test
.\gradlew.bat clean test
```

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 📁 Project Structure

```text
.github/
└── copilot-instructions.md  # GitHub Copilot workspace instructions (always-on)
.junie/
└── guidelines.md            # JetBrains Junie project guidelines
.mvn/
└── wrapper/
    └── maven-wrapper.properties
build/                       # Generated by Gradle — not committed to git
├── reports/tests/test/
│   └── index.html           # Gradle HTML test report
└── test-results/test/       # Raw JUnit XML results
docs/
├── articles/                # Companion material for specific articles
│   └── junit-6-from-scratch.md # Article learning path (JUnit 4 adaptation)
└── guides/                  # Detailed explanations of README topics
    ├── extension-and-listener-registration.md # Maven and Gradle listeners
    └── junit-lifecycle.md # Suite resources and JUnitCore
gradle/wrapper/              # Pinned Gradle distribution and wrapper bootstrap JAR
src/
├── main/java/com/oleynik/qa/workshop/junit/
│   ├── scenarios/
│   │   └── calculator/
│   │       ├── beforejunit/
│   │       │   └── Main.java    # Manual comparison before introducing JUnit
│   │       └── Calculator.java  # Addition and integer division
│   └── topics/
│       ├── annotations/         # DataSource, Retry, RetryConfiguration
│       ├── dataproviders/       # JUnitDataProvider
│       ├── listeners/           # ExecutionListener, AutoDetectedRunListener (RunListener)
│       ├── model/               # MyDoubleWrapper, MyServer, ShoppingCart, User
│       ├── rules/               # DBResourceRule, MonitorRule, retry rules, AssertAll
│       │   └── basic/           # LoggingRule: log the test name before execution
│       ├── runners/             # RetryRunner, ExecutionListenerRunner
│       ├── Factorial.java       # Production code for parameterized tests
│       └── Utils.java           # Helper used by timeout examples
└── test/
    ├── java/com/oleynik/qa/workshop/junit/
    │   ├── scenarios/
    │   │   └── calculator/
    │   │       ├── CalculatorParameterizedTest.java
    │   │       └── CalculatorTest.java
    │   └── topics/
    │       ├── asserts/         # ErrorCollector, AssertAll, AssertJ soft assertions
    │       ├── conditional/     # Assumptions via Assume
    │       ├── ddt/             # Parameterized, JUnitParams, DataProvider, Theories
    │       ├── fixtures/        # ImplicitFixtureTest, InlineFixtureTest, SharedFixtureTest: fresh carts and shared catalog
    │       ├── general/         # Basic assertions, lifecycle, exceptions, timeouts, @Ignore
    │       ├── grouping/        # @Category usage
    │       │   └── categories/  # RegressionTests, SmokeTests marker interfaces
    │       ├── nested/          # HierarchicalContextRunner
    │       ├── order/           # @FixMethodOrder, @OrderWith
    │       ├── repeat/          # Retry runners, retry rules and repeat demos
    │       ├── rules/           # ExternalResource and TestWatcher examples
    │       │   └── basic/       # LoggingRuleTest: registration with @Rule
    │       └── suites/
    │           ├── autodetect/  # AutoDetectedFirstTest, AutoDetectedSecondTest
    │           ├── beforeclass/ # @BeforeClass / @AfterClass on the suite
    │           ├── lifecycle/   # @ClassRule + ExternalResource
    │           └── listener/    # JUnitCore + RunListener
    └── resources/
        └── numbers.csv         # Input data for DataProvider tests
target/                      # Generated by Maven — not committed to git
├── site/
│   └── surefire.html # HTML test report — open in a browser after `mvn site`
└── surefire-reports/        # Raw JUnit XML results (TEST-*.xml) + console output (*.txt)
.gitignore
AGENTS.md                    # AI Agent task recipes and conventions
build.gradle                 # Gradle build — equivalent dependencies and test configuration
gradlew                      # Gradle Wrapper for Unix
gradlew.bat                  # Gradle Wrapper for Windows
LICENSE
mvnw                         # Maven Wrapper for Unix
mvnw.cmd                     # Maven Wrapper for Windows
pom.xml                      # Maven build — dependencies, Surefire config, profiles
README.md                    # This file
settings.gradle              # Gradle project name
```

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🌍 Feature Map

`topics` contains examples of individual JUnit features; `scenarios` contains complete examples that combine several features and can be referenced by multiple articles. The Calculator scenario is in `scenarios/calculator` in both main and test sources.

The manual starting point is [`Main.java`](src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/beforejunit/Main.java); it uses the shared [`Calculator`](src/main/java/com/oleynik/qa/workshop/junit/scenarios/calculator/Calculator.java) and leads into [`CalculatorTest`](src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorTest.java).

| Package / folder | Feature demonstrated | Test class(es) |
| --- | --- | --- |
| `topics/general` | Basic assertions (`assertEquals`, `assertTrue`, `assertNull`, …) | [`AssertTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/AssertTest.java) |
| `topics/general` | Exception testing (`@Test(expected=…)`, `assertThrows`) | [`ExceptionTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/ExceptionTest.java) |
| `topics/general` | Test lifecycle (`@Before`, `@After`, `@BeforeClass`, `@AfterClass`) | [`LifecycleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/LifecycleTest.java) |
| `topics/fixtures` | Fresh/Shared Fixture and In-line/Implicit Setup | [`InlineFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/InlineFixtureTest.java), [`ImplicitFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/ImplicitFixtureTest.java), [`SharedFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/SharedFixtureTest.java) |
| `topics/general` | Hamcrest matchers | [`HamcrestTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/HamcrestTest.java) |
| `topics/general` | Timeouts (`@Test(timeout=…)`) | [`TimeoutTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/TimeoutTest.java) |
| `topics/general` | Ignoring / disabling tests (`@Ignore`) | [`IgnoringTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/IgnoringTest.java) |
| `topics/general` | Custom [`ExecutionListener`](src/main/java/com/oleynik/qa/workshop/junit/topics/listeners/ExecutionListener.java) registered by [`ExecutionListenerRunner`](src/main/java/com/oleynik/qa/workshop/junit/topics/runners/ExecutionListenerRunner.java) | [`ExecutionListenerRunnerTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/ExecutionListenerRunnerTest.java) |
| `topics/asserts` | Grouped assertions via `ErrorCollector.checkThat()` and Hamcrest matchers | [`SoftAssertErrorCollectorTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertErrorCollectorTest.java) |
| `topics/asserts` | AssertJ soft assertions | [`SoftAssertionsAssertJTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertionsAssertJTest.java), [`SoftAssertionsAssertJBDDTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertionsAssertJBDDTest.java), [`SoftAssertTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertTest.java) |
| `topics/asserts` | Grouped JUnit assertions via a custom [`AssertAll`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/AssertAll.java) helper and `ErrorCollector` rule | [`SoftAssertErrorCollector2Test`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertErrorCollector2Test.java) |
| `topics/conditional` | Assumptions (`Assume.assumeTrue`, `Assume.assumeThat`) | [`AssumeTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/conditional/AssumeTest.java) |
| `topics/conditional` | Assumptions in `@BeforeClass` | [`AssumeBeforeClassTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/conditional/AssumeBeforeClassTest.java) |
| `topics/ddt` | Parameterized tests — `@RunWith(Parameterized.class)` | [`ParameterizationTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/ParameterizationTest.java), [`Parameterization2Test`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/Parameterization2Test.java) |
| `topics/ddt` | Per-row lifecycle (`@BeforeParam` / `@AfterParam`) | [`BeforeAfterParameterizationTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/BeforeAfterParameterizationTest.java) |
| `topics/ddt` | JUnitParams (`@RunWith(JUnitParamsRunner.class)`, `@Parameters`) | [`JUnitParamsTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/JUnitParamsTest.java) |
| `topics/ddt` | TNG DataProvider integration ([`numbers.csv`](src/test/resources/numbers.csv)) | [`DataProviderTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/DataProviderTest.java), [`DataProvider2Test`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/DataProvider2Test.java) |
| `topics/ddt` | Repeated execution with identical JUnitParams rows | [`JUnitParamsTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/JUnitParamsTest.java) |
| `topics/ddt` | Theories — `@Theory` + `@DataPoints` (Cartesian-style) | [`TheoryTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/TheoryTest.java) |
| `topics/nested` | Nested test classes (`HierarchicalContextRunner`) | [`NestedTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/nested/NestedTest.java) |
| `topics/grouping` | `@Category` with custom marker interfaces | [`CategoriesTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/CategoriesTest.java) |
| `topics/order` | Test execution ordering (`@FixMethodOrder`, `@OrderWith`) | [`FixMethodOrderTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/order/FixMethodOrderTest.java), [`ExecutionOrderWithTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/order/ExecutionOrderWithTest.java) |
| `topics/rules/basic` | First rule (`TestWatcher.starting`, `@Rule`) | [`LoggingRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/basic/LoggingRuleTest.java) |
| `topics/rules` | External resource rule (`@Rule ExternalResource`) | [`ExternalResourceRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/ExternalResourceRuleTest.java) |
| `topics/rules` | `TestWatcher` rule ([`MonitorRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/MonitorRule.java)) | [`TestWatcherRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/TestWatcherRuleTest.java) |
| `topics/rules` | Per-test timeout rule, lifecycle scope, and `ThreadLocal` context | [`TimeoutRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/TimeoutRuleTest.java) |
| `topics/repeat` | Retry via custom runner (`@RunWith(RetryRunner.class)`) | [`RetryRunnerTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetryRunnerTest.java) |
| `topics/repeat` | Retry via test-level rule ([`RetryTestRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/RetryTestRule.java)) | [`RetriedTestRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetriedTestRuleTest.java) |
| `topics/repeat` | Retry via method-level rule ([`RetryMethodRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/RetryMethodRule.java)) | [`RetriedMethodRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetriedMethodRuleTest.java) |
| `topics/suites/lifecycle` | Suite lifecycle via `@ClassRule ExternalResource` — `@BeforeSuite` / `@AfterSuite` emulation | [`BeforeAfterSuite`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/lifecycle/BeforeAfterSuite.java), [`SuiteLifecycleFirstCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/lifecycle/SuiteLifecycleFirstCase.java), [`SuiteLifecycleSecondCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/lifecycle/SuiteLifecycleSecondCase.java) |
| `topics/suites/beforeclass` | Suite lifecycle via `@BeforeClass` / `@AfterClass` directly on the suite class | [`BeforeClassSuite`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/beforeclass/BeforeClassSuite.java), [`BeforeClassFirstCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/beforeclass/BeforeClassFirstCase.java), [`BeforeClassSecondCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/beforeclass/BeforeClassSecondCase.java) |
| `topics/suites/listener` | Suite lifecycle via `JUnitCore` + `RunListener` (`testRunStarted` / `testRunFinished`) | [`JUnitCoreRunnerTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/JUnitCoreRunnerTest.java), [`SuiteRunListener`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/SuiteRunListener.java), [`ListenerFirstCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/ListenerFirstCase.java), [`ListenerSecondCase`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/ListenerSecondCase.java) |
| `topics/suites/autodetect` | External listener registration: Surefire JUnit listener / Gradle TestListener | [`AutoDetectedFirstTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/autodetect/AutoDetectedFirstTest.java), [`AutoDetectedSecondTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/autodetect/AutoDetectedSecondTest.java) |

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 📖 Article Companions

This repository is also used as companion code for articles and tutorials.

### [JUnit 6 from Scratch: What a Test Framework Actually Does](https://medium.com/@andrei.oleynik/junit-6-from-scratch-6d4be3f04974)

A beginner-friendly introduction that starts with manual checks in `main()` and
gradually introduces test discovery, assertions, lifecycle, fixtures,
parameterized tests, tags, assumptions, exceptions, parallel execution,
build tools, and extensions.

The article describes JUnit 6; this branch adapts its examples to **JUnit 4.13.2**,
using categories, `@Ignore`, and rules in place of tags, `@Disabled`, and extensions.

➡️ [Follow the article learning path](docs/articles/junit-6-from-scratch.md)

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🌱 Beginner Learning Path

Work through these topics in order; each builds on the previous one.

<a id="beginner-1-basic-assertions"></a>

### 1. Basic assertions

[`AssertTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/AssertTest.java)

Learn `assertEquals`, `assertTrue`, `assertNull`, and `fail`.

<a id="beginner-2-grouped-assertions"></a>

### 2. Grouped assertions

[`SoftAssertErrorCollector2Test`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertErrorCollector2Test.java)
uses standard JUnit 4 `assertEquals`, `assertTrue`, and `assertFalse` with a custom
[`AssertAll`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/AssertAll.java) helper and an `ErrorCollector` rule to report collected failures together.
JUnit 4 has no built-in Jupiter `assertAll()`.
For `ErrorCollector.checkThat()` with Hamcrest matchers, see
[`SoftAssertErrorCollectorTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertErrorCollectorTest.java).

<a id="beginner-3-test-lifecycle"></a>

### 3. Test lifecycle

In [`LifecycleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/LifecycleTest.java), JUnit calls the static `@BeforeClass` and `@AfterClass` methods once for the class. Each test gets its own setup and teardown:

```text
@BeforeClass
  @Before → test → @After
  @Before → test → @After
@AfterClass
```

The example prints these calls. The [Fixtures](#beginner-4-fixtures) examples show the state that lifecycle methods can prepare.

<a name="3-fixtures-in-line-vs-implicit-setup"></a>
<a id="beginner-4-fixtures"></a>

### 4. Fixtures

[`InlineFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/InlineFixtureTest.java),
[`ImplicitFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/ImplicitFixtureTest.java),
[`SharedFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/SharedFixtureTest.java)

A **fixture** is the prepared state, data, objects, or resources needed by a test.
Lifecycle methods such as `@Before` prepare it; they are not the fixture itself.

| Concept            | What it describes                                                    | Example                                                                                  |
|--------------------|----------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| **Fresh Fixture**  | State created separately for each test.                              | Each example gives every test a new [`ShoppingCart`](src/main/java/com/oleynik/qa/workshop/junit/topics/model/ShoppingCart.java).                                      |
| **Shared Fixture** | A fixture, or part of it, reused by several tests.                   | [`SharedFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/SharedFixtureTest.java) creates one immutable price catalog for the class in `@BeforeClass`. |
| **In-line Setup**  | Preparation written directly inside the test method.                 | [`InlineFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/InlineFixtureTest.java) creates the cart in each test.                                       |
| **Implicit Setup** | Common preparation performed by a lifecycle method before each test. | [`ImplicitFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/ImplicitFixtureTest.java) and [`SharedFixtureTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/fixtures/SharedFixtureTest.java) create their carts in `@Before`.           |

Fresh/Shared Fixture describes reuse; In-line/Implicit Setup describes where preparation happens.
The first two classes compare the same cart scenarios with different setup locations.
Their scenario-specific prices and quantities stay visible in each test.
The shared example combines reusable reference data with a fresh mutable cart,
so tests do not depend on each other's changes or execution order.
These in-memory fixtures need no explicit teardown; external resources may need cleanup.

<a id="beginner-5-ignoring-tests"></a>

### 5. Ignoring tests

[`IgnoringTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/IgnoringTest.java)

The reason in `@Ignore` identifies BUG-123: the calculator still allows integer overflow.

<a id="beginner-6-test-names"></a>

### 6. Test names in reports

Ordinary JUnit 4 tests use their Java method names in reports. In [`CalculatorParameterizedTest`](src/test/java/com/oleynik/qa/workshop/junit/scenarios/calculator/CalculatorParameterizedTest.java), `@Parameters(name = "{index}: {0} + {1} = {2}")` gives each data row its own label, such as `0: 2 + 3 = 5`. See [Parameterized tests](#beginner-7-parameterized-tests) for the naming patterns used by each runner.

<a id="beginner-7-parameterized-tests"></a>

### 7. Parameterized tests

[`ParameterizationTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/ParameterizationTest.java)

Drive one test method with many data rows using `@RunWith(Parameterized.class)`.

Readable invocation names show the inputs and expected result in IDE results and
reports. JUnit 4 and the additional libraries in this branch use different annotations:

| Runner / library         | Where to configure the name            | Example                                            |
|--------------------------|----------------------------------------|----------------------------------------------------|
| JUnit 4 `Parameterized`  | `@Parameters` on the data method       | `@Parameters(name = "{index}: {0}! = {1}")`        |
| JUnitParams              | `@TestCaseName` on the test method     | `@TestCaseName("{index}: {0} * {1} = {2}")`        |
| TNG `DataProviderRunner` | `@DataProvider` on the provider method | `@DataProvider(format = "%m[%i: %p[0]! = %p[1]]")` |

`{0}`, `{1}`, etc. select arguments by position; TNG uses `%p[0]`, `%p[1]`, etc.
`{index}` and `%i` number data rows starting at **0** in these libraries.
TNG's `%m` adds the test method name. Retaining the index distinguishes repeated
rows, such as the three identical multiplication cases in [`JUnitParamsTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/JUnitParamsTest.java).
The expected value is supplied by the data source: a display name does not compute
or assert the result.

See [JUnit 4 parameterized test names](https://junit.org/junit4/javadoc/4.13.2/org/junit/runners/Parameterized.html).

<a id="beginner-8-categories"></a>

### 8. Categories

[`CategoriesTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/CategoriesTest.java)

Mark tests as [`SmokeTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/SmokeTests.java) or [`RegressionTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/RegressionTests.java) and run subsets from the command line.

<a id="beginner-9-exception-testing"></a>

### 9. Exception testing

[`ExceptionTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/ExceptionTest.java)

Use `@Test(expected=…)` and the modern `assertThrows` (available since JUnit 4.13).

<a id="beginner-10-timeouts"></a>

### 10. Timeouts

[`TimeoutTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/TimeoutTest.java) uses `@Test(timeout = 2000)` to give the test method two seconds. To include setup and teardown in the time limit, see the [Timeout rule](#timeout-rule).

<a id="beginner-11-assumptions"></a>

### 11. Assumptions

[`AssumeTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/conditional/AssumeTest.java)
Skip tests dynamically when preconditions are not met.

<a id="beginner-12-nested-tests"></a>

### 12. Nested tests

[`NestedTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/nested/NestedTest.java)

Organise related scenarios using inner context classes with `HierarchicalContextRunner`.

**Run all workshop tests:**

```bash
# Maven
./mvnw clean test

# Gradle
./gradlew clean test
```

<a id="beginner-13-html-report-generation"></a>

### 13. HTML Report Generation

```bash
# Maven
./mvnw clean site

# Gradle
./gradlew clean test
```

Maven writes the report to `target/site/surefire.html`; Gradle writes it to
`build/reports/tests/test/index.html` automatically as part of the standard `test` task.

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🎯 Advanced Learning Path

These topics assume familiarity with JUnit 4 basics.

<a id="advanced-1-custom-category-interfaces"></a>

### 1. Custom Category Interfaces

[`CategoriesTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/CategoriesTest.java) uses marker interfaces ([`SmokeTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/SmokeTests.java), [`RegressionTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/RegressionTests.java)), applied with `@Category`.
Combine multiple categories on one test method and filter runs with Maven profiles.

<a id="advanced-2-csv-and-external-data-providers"></a>

### 2. CSV & External Data Providers

[`DataProviderTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/DataProviderTest.java) defines its provider locally. [`DataProvider2Test`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/DataProvider2Test.java) uses [`JUnitDataProvider`](src/main/java/com/oleynik/qa/workshop/junit/topics/dataproviders/JUnitDataProvider.java) to read [`numbers.csv`](src/test/resources/numbers.csv) from the path supplied by [`@DataSource`](src/main/java/com/oleynik/qa/workshop/junit/topics/annotations/DataSource.java).

<a id="advanced-3-junitparams"></a>

### 3. JUnitParams

[`JUnitParamsTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/JUnitParamsTest.java)

Use `@RunWith(JUnitParamsRunner.class)` with `@Parameters` for cleaner, more readable parameterized
tests that keep parameters close to the test method.

<a id="advanced-4-theories"></a>

### 4. Theories (`@Theory` + `@DataPoints`)

[`TheoryTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/TheoryTest.java)

Use `@RunWith(Theories.class)` with `@DataPoints` and `@FromDataPoints` to generate all combinations
of parameter sets automatically — the JUnit 4 native approach to Cartesian-style parameterization.

<a id="advanced-5-assertj-fluent-and-soft-assertions"></a>

### 5. AssertJ fluent and soft assertions

[`SoftAssertionsAssertJTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertionsAssertJTest.java), [`SoftAssertionsAssertJBDDTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertionsAssertJBDDTest.java)

Use fluent assertions and collect multiple assertion failures with soft assertions.
These JUnit 4 examples register `JUnitSoftAssertions` and `JUnitBDDSoftAssertions`
as public `@Rule` fields; the rules report collected failures automatically after
each test. The BDD variant uses `then(...)`.
For explicit collection with `SoftAssertions.assertAll()`, see
[`SoftAssertTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/asserts/SoftAssertTest.java).

<a id="advanced-6-hamcrest-matchers"></a>

### 6. Hamcrest matchers

[`HamcrestTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/HamcrestTest.java)

Write expressive assertions with `org.hamcrest.MatcherAssert.assertThat` and
matchers in ordinary `org.junit.Test` methods.

<a id="advanced-7-rules"></a>

### 7. Rules: `ExternalResource` & `TestWatcher`

**First rule:** [`LoggingRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/basic/LoggingRuleTest.java)
registers [`LoggingRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/basic/LoggingRule.java)
as a public, non-static `@Rule` field. The rule extends JUnit 4's `TestWatcher`
and overrides only `starting(Description)` to print the test name before execution.
Run it and observe `Starting test: adds_two_numbers` followed by `Running the test body`.
This is the JUnit 4 counterpart of the article's introductory `LoggingExtension`;
JUnit 4 uses rules here instead of Jupiter's `BeforeEachCallback` and `@ExtendWith`.

**Advanced rules:**
[`ExternalResourceRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/ExternalResourceRuleTest.java)
uses [`DBResourceRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/DBResourceRule.java) (`ExternalResource`) to manage resource setup and cleanup.
[`TestWatcherRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/TestWatcherRuleTest.java)
uses [`MonitorRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/MonitorRule.java) (`TestWatcher`) to observe test outcomes.

#### Timeout rule

[`TimeoutRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/rules/TimeoutRuleTest.java)
uses JUnit 4's built-in `org.junit.rules.Timeout`:

```java
@Rule
public Timeout timeout = Timeout.seconds(2);
```

The same limit applies to each test separately, including its `@Before` and
`@After` methods; it is not a shared time budget for the whole class.
The rule runs this lifecycle in a worker thread. Both tests verify that the
`ThreadLocal` value prepared in `@Before` is available during the test, and
`@After` checks the context and thread before removing the value in a `finally` block.
One test also simulates a short operation with `Thread.sleep(100)`.

Compare with [`TimeoutTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/general/TimeoutTest.java):
`@Test(timeout = ...)` limits only the test method and runs it on a different
thread from `@Before` and `@After`. An ordinary `ThreadLocal` initialized during
setup is therefore not automatically available in that test method.
Use either mechanism on its own in these examples so the threading behavior
remains clear. See the [JUnit 4 timeout documentation](https://junit.org/junit4/javadoc/4.13.2/org/junit/Test.html).

Run this example with your chosen build tool:

```bash
# Maven
./mvnw test -Dtest=TimeoutRuleTest

# Gradle
./gradlew test --tests "*TimeoutRuleTest"
```

Both tests should pass.

For comparison with JUnit 5/6: Jupiter's `@Timeout(threadMode = SAME_THREAD)` and
`SEPARATE_THREAD` control the test method's thread; lifecycle methods are outside that timeout.
JUnit 4's `Timeout` rule wraps setup, the test, and cleanup together.
See the [Jupiter timeout comparison](https://docs.junit.org/current/writing-tests/timeouts.html).

<a id="advanced-8-test-execution-order"></a>

### 8. Test Execution Order

- [`FixMethodOrderTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/order/FixMethodOrderTest.java) — `@FixMethodOrder(MethodSorters.NAME_ASCENDING)`
- [`ExecutionOrderWithTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/order/ExecutionOrderWithTest.java) — `@OrderWith(Alphanumeric.class)` (JUnit 4.13+)

Two ways to control method execution order in JUnit 4.

This is a demonstration of the ordering API. Keep tests independent: do not use
ordering to make one test depend on state or results produced by another.
Each test should prepare its own fixture and pass when run on its own.

<a id="advanced-9-retry-strategies"></a>

### 9. Retry Strategies

- [`RetryRunnerTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetryRunnerTest.java) uses [`RetryRunner`](src/main/java/com/oleynik/qa/workshop/junit/topics/runners/RetryRunner.java) and [`@RetryConfiguration`](src/main/java/com/oleynik/qa/workshop/junit/topics/annotations/RetryConfiguration.java) to set the maximum number of attempts.
- [`RetriedTestRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetriedTestRuleTest.java) registers [`RetryTestRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/RetryTestRule.java) with `@Rule`. The test opts into retries with [`@Retry`](src/main/java/com/oleynik/qa/workshop/junit/topics/annotations/Retry.java).
- [`RetriedMethodRuleTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/repeat/RetriedMethodRuleTest.java) shows the corresponding `MethodRule` implementation in [`RetryMethodRule`](src/main/java/com/oleynik/qa/workshop/junit/topics/rules/RetryMethodRule.java).

<a id="advanced-10-repeated-execution"></a>

### 10. Repeated Execution

In [`JUnitParamsTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/ddt/JUnitParamsTest.java), the multiplication method receives three identical rows (`2, 2, 4`). JUnitParams reports three invocations, even when the first passes. The `{index}` in `@TestCaseName` distinguishes the rows in the report.

<a name="10-parallel-test-execution"></a>
<a id="advanced-11-parallel-test-execution"></a>

### 11. Parallel Test Execution

Parallel execution is enabled by default in both build tools: classes may run
concurrently, while methods within each ordinary class remain sequential.
This matches the execution pattern in the [article learning path](docs/articles/junit-6-from-scratch.md#parallel-execution),
using JUnit 4 mechanisms rather than Jupiter configuration properties.

**Maven — two ways to configure JUnit Vintage**

[Surefire 3.6.0+](https://maven.apache.org/surefire/maven-surefire-plugin/whats-new-3-6-0.html)
automatically runs JUnit 4 tests through the Vintage engine on the JUnit Platform.
Both configuration styles below work; use one at a time.

**1. Surefire options — active by default**

[`pom.xml`](pom.xml) defines the project properties `parallel=classes` and
`threadCount=3` and references them in the Surefire configuration:

```xml
<configuration>
    <parallel>${parallel}</parallel>
    <threadCount>${threadCount}</threadCount>
</configuration>
```

Classes run concurrently, with a pool size of three; methods within each ordinary
class run sequentially. The property references let `-Dparallel` and
`-DthreadCount` override these defaults from the command line.

| `parallel` value    | What runs concurrently with Surefire 3.6.1 / Vintage                                                                 |
|---------------------|----------------------------------------------------------------------------------------------------------------------|
| `methods`           | Methods within each class                                                                      |
| `classes`           | Top-level classes (the project default), including separately discovered suite classes; methods within an ordinary class remain sequential |
| `classesAndMethods` | Classes and methods                                                                                                  |
| `both`              | Legacy alias for `classesAndMethods`                                                                                 |
| `none`              | Sequential execution                                                                                                 |

**Version-specific limitation:** Surefire 3.6.1 does not map the old `suites`
and `all` values to Vintage's class or method parallelism flags.
The `all` demo run warns that no scope is defined and falls back to sequential
execution despite a successful build. Use `classes` for separately discovered
suite classes, or `classesAndMethods` for class and method parallelism.
See [Surefire 3.6.1's conversion to Vintage parameters](https://github.com/apache/maven-surefire/blob/surefire-3.6.1/maven-surefire-common/src/main/java/org/apache/maven/plugin/surefire/AbstractSurefireMojo.java#L1635-L1664).

**2. Vintage parameters — commented alternative in POM**

To configure the engine directly, comment out the two Surefire option elements
above and uncomment the `configurationParameters` block inside Surefire's
`properties` element:

```xml
<properties>
    <configurationParameters>
        junit.vintage.execution.parallel.enabled=true
        junit.vintage.execution.parallel.classes=true
        junit.vintage.execution.parallel.methods=false
        junit.vintage.execution.parallel.pool-size=3
    </configurationParameters>
</properties>
```

This produces the same class-level parallelism with sequential methods. These are `junit.vintage.*`
settings for JUnit 4 tests, not `junit.jupiter.*` settings. With `enabled=true`,
set `classes=true` to parallelize classes, `methods=true` to parallelize methods,
or both to parallelize both levels. If both are false, execution is sequential.

When using this alternative, edit the parameters in that block directly;
`-Dparallel` and `-DthreadCount` do not override its explicit values. Set
`junit.vintage.execution.parallel.enabled=false` in the block to disable it.
See [Vintage parallel execution](https://docs.junit.org/5.14.5/migrating-from-junit4.html#parallel-execution).

**Gradle — parallel classes in separate JVMs**

[`build.gradle`](build.gradle) uses the native JUnit 4 runner (`useJUnit`).
Its shared `configureWorkshopTest` configuration enables parallel forks for
`test`, `smokeTest`, and `regressionTest`:

```groovy
testTask.maxParallelForks = 3
```

Gradle runs test classes in up to three separate JVM processes, subject to its
worker limit. This setting does not parallelize methods within a class.
Set it to `1` to return to a single test process.

Gradle has no Surefire-style `parallel=suites` or `parallel=all` setting.
Separately discovered `@RunWith(Suite.class)` classes can run in different forks;
our two-suite check confirmed this. A single suite is submitted as one class to
one fork: `maxParallelForks` does not split its members or methods across JVMs.
A custom runner can introduce its own concurrency. Keep suite members named
`*Case` so they are not also discovered and run independently.
See [Gradle test execution](https://docs.gradle.org/current/userguide/java_testing.html#sec:test_execution).

Run the usual test command for your chosen build tool; no extra parallel flag is needed:

```bash
./mvnw clean test
./gradlew clean test
```

These defaults belong to the build tools. Direct IDE test runs do not automatically
inherit them; IDE runs delegated to Maven or Gradle use that build's configuration.
There is no shared `junit-platform.properties` in this branch: Gradle's native
`useJUnit` runner does not consume Vintage configuration parameters.

> **Independent tests:** parallel tests must not rely on execution order or share
> mutable state without coordination. Separate JVMs still share external resources
> such as files and databases. Keep ordering demonstrations sequential when observing
> `@FixMethodOrder` or `@OrderWith`.

#### Advanced: parallel classes and methods

The article's default keeps methods sequential. To allow both classes and methods
to run concurrently with Maven, override the Surefire project properties:

```bash
./mvnw clean test -Dparallel=classesAndMethods -DthreadCount=3
```

For method-only parallelism, with classes processed sequentially:

```bash
./mvnw clean test -Dparallel=methods -DthreadCount=3
```

If using the commented Vintage alternative instead, set both `classes=true` and
`methods=true` for full parallelism, or `classes=false` and `methods=true` for
method-only parallelism. Gradle's `maxParallelForks` controls processes, not
method-level concurrency; a custom runner is a separate option.

**Alternative — `ConcurrentTestRunner`** (`junit-runners` is already in `pom.xml`):

```java
@RunWith(ConcurrentTestRunner.class)
public class MyParallelTest { ... }
```

Runs methods within a single class concurrently, independent of Surefire config.

<a id="advanced-12-category-based-filtering"></a>

### 12. Maven Profiles & Gradle Tasks (Category-based filtering)

Categories used in this project: [`SmokeTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/SmokeTests.java) and [`RegressionTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/RegressionTests.java) (marker interfaces in `topics/grouping/categories/`).

**Direct category filtering (works out of the box):**

```bash
# Run only Smoke tests
./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests

# Run only Regression tests
./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
```

**Via Maven profiles or dedicated Gradle tasks:**

```bash
./mvnw clean test -P smoke
./gradlew clean smokeTest

./mvnw clean test -P regression
./gradlew clean regressionTest
```

> Each profile activates the matching `<groups>` filter in the Surefire configuration or Gradle `useJUnit` category filter
> using the fully-qualified category class name ([`SmokeTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/SmokeTests.java) / [`RegressionTests`](src/test/java/com/oleynik/qa/workshop/junit/topics/grouping/categories/RegressionTests.java)), and automatically excludes
> `*Suite.java` / `*Suite.class` classes, which have no `@Category` annotation and would otherwise interfere with
> filtered runs. Profile IDs match the master-branch convention — `smoke` and `regression`.

<a name="12-test-suite-beforesuite--aftersuite-emulation"></a>
<a id="advanced-13-suite-lifecycle"></a>

### 13. Test Suite (`@BeforeSuite` / `@AfterSuite` emulation)

JUnit 4 has no native `@BeforeSuite` / `@AfterSuite`.
Explore [`BeforeAfterSuite`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/lifecycle/BeforeAfterSuite.java)
for a suite-scoped `@ClassRule` resource, and
[`BeforeClassSuite`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/beforeclass/BeforeClassSuite.java)
for setup and cleanup with `@BeforeClass` / `@AfterClass`.
Each wraps the selected suite. Run the suite entry class to include its hooks;
running a member class directly bypasses them.

[`JUnitCoreRunnerTest`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/JUnitCoreRunnerTest.java)
shows one explicit `JUnitCore.run(...)` call observed by
[`SuiteRunListener`](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/listener/SuiteRunListener.java).

| Example                                              | Scope                                               |
|------------------------------------------------------|-----------------------------------------------------|
| Suite `@ClassRule` or `@BeforeClass` / `@AfterClass` | One execution of the suite class.                   |
| `JUnitCore` + `RunListener`                          | The classes passed to the explicit `run(...)` call. |

Run an example with your chosen build tool:

```bash
./mvnw test -Dtest=BeforeAfterSuite                     # Maven
./gradlew test --tests "*BeforeAfterSuite"              # Gradle
```

The workshop names suite members `*Case` to avoid duplicate discovery.
See [the suite lifecycle guide](docs/guides/junit-lifecycle.md)
for all three examples, commands, cleanup behavior, and comparison with Jupiter.

<a name="13-external-listener-registration-maven-and-gradle"></a>
<a id="advanced-14-external-listener-registration"></a>

### 14. External Listener Registration (Maven and Gradle)

Observe test execution without adding listener registration to individual test classes.
Explore the [two demo tests](src/test/java/com/oleynik/qa/workshop/junit/topics/suites/autodetect).
Maven registers [`AutoDetectedRunListener`](src/main/java/com/oleynik/qa/workshop/junit/topics/listeners/AutoDetectedRunListener.java)
through Surefire; Gradle registers a Gradle `TestListener` in the test task.
JUnit run events can occur several times per Maven execution;
Gradle's root-descriptor filter observes the aggregate test execution of that task.
For shared-resource setup and cleanup, see the [suite lifecycle examples](#advanced-13-suite-lifecycle).

Run the isolated demo with your chosen build tool:

```bash
./mvnw test -P autodetect-listener-demo                  # Maven
./gradlew autodetectListenerDemoTest                    # Gradle
```

See [registration steps, observed callbacks, and documentation](docs/guides/extension-and-listener-registration.md).

## 💻 Command Examples

> 💡 Commands below are provided in pairs for **Maven** and **Gradle**. Select the commands corresponding to your chosen build system.

### Run all tests

```bash
./mvnw clean test
./gradlew clean test
```

### Run a single test class

**Bash**

```bash
./mvnw clean test -Dtest=AssertTest
./gradlew clean test --tests "AssertTest"
```

**Windows PowerShell**

```powershell
.\mvnw.cmd test "-Dtest=AssertTest"
.\gradlew.bat test --tests "AssertTest"
```

In PowerShell, use `.\` to run a wrapper from the current directory and quote the entire Maven `-D` argument.

### Run a single test method

```bash
./mvnw clean test -Dtest=AssertTest#assert_equals_multiplication_test
./gradlew clean test --tests "*AssertTest.assert_equals_multiplication_test"
```

### Run multiple test classes

```bash
./mvnw clean test -Dtest=AssertTest,HamcrestTest
./gradlew clean test --tests "*AssertTest" --tests "*HamcrestTest"
```

### Run test methods matching a pattern

```bash
./mvnw clean test -Dtest=AssertTest#assert_equals*
./gradlew clean test --tests "*AssertTest.assert_equals*"
```

### Run test methods matching multiple patterns

```bash
./mvnw clean test -Dtest=AssertTest#assert_equals*+assert_boolean*
./gradlew clean test --tests "*AssertTest.assert_equals*" --tests "*AssertTest.assert_boolean*"
```

### Run tests in parallel

Parallel execution is already enabled. With the default Surefire configuration,
you can explicitly select or override its mode and pool size:

```bash
./mvnw clean test -Dparallel=methods -DthreadCount=3
./mvnw clean test -Dparallel=classes -DthreadCount=3
# Disable Surefire-managed parallel execution for this run
./mvnw clean test -Dparallel=none

# Gradle uses maxParallelForks from build.gradle
./gradlew clean test
```

These Maven overrides apply to the active Surefire options, not the commented
Vintage alternative. See [Parallel Test Execution](#advanced-11-parallel-test-execution)
for both approaches and the different Gradle behavior.

### Rerun failing tests automatically (e.g. flaky tests)

```bash
./mvnw clean test -Dsurefire.rerunFailingTestsCount=2
./gradlew clean test -PretryCount=2
```

### Run tests by category

```bash
# Full category class name is required in JUnit 4
./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests

./mvnw clean test -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
```

> ⚠️ In JUnit 4, `-Dgroups` and `-DincludeCategories` require the **fully-qualified class name** of the category interface,
> unlike JUnit 5+ where short tag strings are used (e.g. `-Dgroups=smoke`).

### Run tests via Maven profile or dedicated Gradle task

```bash
./mvnw clean test -P smoke
./gradlew clean smokeTest

./mvnw clean test -P regression
./gradlew clean regressionTest
```

### Run only a specific suite

```bash
# @ClassRule ExternalResource approach
./mvnw test "-Dtest=BeforeAfterSuite"
./gradlew test --tests "*BeforeAfterSuite"

# @BeforeClass / @AfterClass approach
./mvnw test "-Dtest=BeforeClassSuite"
./gradlew test --tests "*BeforeClassSuite"
```

> Both suites are also discovered automatically by `./mvnw clean test` and `./gradlew clean test` because `pom.xml` and `build.gradle` include `*Suite` classes in discovery.  
> ⚠️ **Naming convention:** suite-member classes (e.g. `SuiteLifecycleFirstCase`) are named `*Case`, **not** `*Test` or `*Tests`.  
> This prevents Surefire and Gradle from discovering them as standalone tests and running them **twice** —  
> once directly by Surefire / Gradle and once again through the suite.

### Run external listener registration demo

```bash
# Maven profile (listener registered via Surefire <properties>)
./mvnw clean test -P autodetect-listener-demo

# Gradle task (Gradle TestListener observing the root descriptor)
./gradlew clean autodetectListenerDemoTest
```

> *(Note: `-P autodetect-extension-demo` and `./gradlew clean autodetectExtensionDemoTest` are also supported as aliases for command parity with the master branch).*

### Compile, test, and package

```bash
./mvnw clean package
./gradlew clean build
```

### Compile and package without running tests

```bash
./mvnw clean package -DskipTests
./gradlew clean assemble
```

### Generate an HTML test report

```bash
./mvnw clean surefire-report:report
./gradlew clean test
```

> Maven report: `target/reports/surefire.html` — this is the **standalone** goal ([mojo](https://maven.apache.org/plugin-developers/index.html)) execution, which uses its own default output directory.<br>
> Gradle report: `build/reports/tests/test/index.html`

### Generate the full Maven site or standard Gradle test report

```bash
./mvnw clean site
./gradlew clean test
```

> Maven report: `target/site/surefire.html` — running the Surefire Report Plugin as part of `mvn site` places it alongside the rest of the generated site pages, under a different path than the standalone `surefire-report:report` goal above.<br>
> Gradle report: `build/reports/tests/test/index.html`

### Enable full debug logging for troubleshooting

```bash
./mvnw clean test -X
./gradlew clean test --debug
```

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🧩 Supported Versions

| Maven/Gradle artifact             | Version   | Purpose                                                                                                                        |
|-----------------------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------|
| `junit:junit`                     | `4.13.2`  | JUnit 4 core — `@Test`, `@Before`, `@After`, `@BeforeClass`, `@AfterClass`, `@Ignore`, `@Rule`, `@ClassRule`, `@RunWith`       |
| `JUnitParams`                     | `1.1.1`   | `@RunWith(JUnitParamsRunner.class)` + `@Parameters` — cleaner parameterized test syntax than the built-in Parameterized runner |
| `junit4-dataprovider`             | `2.12`    | TNG-style `@DataProvider` integration for JUnit 4                                                                              |
| `junit-runners`                   | `1.3`     | NitorCreations concurrent test runner and other utilities                                                                      |
| `junit-hierarchicalcontextrunner` | `4.12.2`  | Enables nested test classes like JUnit 5+ `@Nested` via `HierarchicalContextRunner`                                            |
| `assertj-core`                    | `3.27.7`  | Fluent assertion library; `SoftAssertions` for collecting multiple failures                                                    |
| `hamcrest-library`                | `3.0`     | Matcher-based assertions — `assertThat(value, matcher)`                                                                        |
| `lombok`                          | `1.18.48` | `@Builder`, `@Data` — compile-time code generation; reduces boilerplate in model classes                                       |
| `opencsv`                         | `5.12.0`  | CSV file parsing for data-driven tests                                                                                         |
| `org.gradle.test-retry`           | `1.6.5`   | Gradle plugin behind the `-PretryCount=N` command                                                                              |
| Java `--release`                  | `17`      | Java language level for compilation — enforces JDK 17 API surface (`<release>` is stricter than `<source>`+`<target>`)         |

> **Note on Hamcrest:** `junit:junit:4.13.2` bundles `hamcrest-core:1.3`, which is excluded in `pom.xml`.
> `hamcrest-library` is declared explicitly to get the full matcher library instead of the minimal core.

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🚦 CI / CD

This project uses **GitHub Actions** with a manually triggered workflow.

### Workflow — `maven.yml`

Triggered manually from **Actions → Run workflow** on GitHub.

| Input    | Required | Description                                                                                                                                                                     |
|----------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `groups` | No       | Category filter for the by-category job (fully-qualified class name, e.g. `com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests`). Leave empty to skip that job. |

### Jobs

| Job          | Name                          | Runs when                             | Maven command                            | Equivalent Gradle command                                                         |
|--------------|-------------------------------|---------------------------------------|------------------------------------------|-----------------------------------------------------------------------------------|
| `regression` | Regression — all tests        | Always                                | `./mvnw -B clean site`                   | `./gradlew --no-daemon clean test`                                                |
| `by-tag`     | By category — `{groups}`      | Only when `groups` input is filled in | `./mvnw -B clean site -Dgroups={groups}` | `./gradlew --no-daemon clean test -DincludeCategories={groups}`                   |

The current GitHub Actions workflow executes the Maven commands; the Gradle column shows the equivalent commands for
local use or for adding a Gradle-based workflow later.

Each job uploads two artifacts after completion — including on failure (`if: always()`):

| Artifact                                        | Source path                | Contents                                                               |
|-------------------------------------------------|----------------------------|------------------------------------------------------------------------|
| `surefire-report` / `surefire-report-{tag}`     | `target/site/`             | Full HTML report — open `surefire.html` in a browser            |
| `junit-xml-results` / `junit-xml-results-{tag}` | `target/surefire-reports/` | Raw JUnit XML files — compatible with CI dashboards and report parsers |

### How to trigger

1. Go to the **Actions** tab on GitHub
2. Select **Java CI with Maven** in the left panel
3. Click **Run workflow**
4. Optionally fill in the **`groups`** field with a fully-qualified category class name (e.g. `com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests`) to also run the by-category job
5. Click **Run workflow**

### Downloading the reports

1. Click the completed workflow run
2. Scroll to **Artifacts** → download **`surefire-report`** (HTML) or **`junit-xml-results`** (XML)
3. Open `surefire.html` in a browser

### Generating the report locally

```bash
# All tests
./mvnw clean site
./gradlew clean test

# By category (JUnit 4 requires the fully-qualified category class name)
./mvnw clean site -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.SmokeTests

./mvnw clean site -Dgroups=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
./gradlew clean test -DincludeCategories=com.oleynik.qa.workshop.junit.topics.grouping.categories.RegressionTests
```

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🤖 AI Assistant Support

This project ships instruction files for AI coding assistants so they automatically follow the project's conventions when generating or editing code.

| File                              | Tool            | Purpose                                                                                                        |
|-----------------------------------|-----------------|----------------------------------------------------------------------------------------------------------------|
| `AGENTS.md`                       | Any AI Agent    | Task recipes and conventions for AI coding agents — add a test class, extension, data provider, tag, etc.      |
| `.github/copilot-instructions.md` | GitHub Copilot  | Always-on workspace instructions — injected into every Copilot suggestion and chat turn                        |
| `.junie/guidelines.md`            | JetBrains Junie | Project guidelines Junie reads before generating code                                                          |

All files encode the same critical conventions:
- naming rules (`*Case` / `*Scenario` for suite members, never `*Test`)
- assertion style (AssertJ first, Hamcrest only in `HamcrestTest`)
- rule/runner placement (`src/main/…/topics/rules/` and `src/main/…/topics/runners/`, not test sources)
- JUnit 4 annotations only (`@Before`, `@After`, `@Ignore`, `@Category`, `@FixMethodOrder`) — no Jupiter annotations on the classpath
- suite lifecycle via `@ClassRule ExternalResource`, `@BeforeClass`/`@AfterClass`, or `JUnitCore` + `RunListener`

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 📚 Additional Resources

- [JUnit 4 Documentation](https://junit.org/junit4/)
- [JUnit 4 JavaDoc](https://junit.org/junit4/javadoc/latest/)
- [JUnitParams](https://github.com/Pragmatists/JUnitParams)
- [TNG DataProvider for JUnit 4](https://github.com/TNG/junit-dataprovider)
- [HierarchicalContextRunner](https://github.com/bechte/junit-hierarchical-context-runner)
- [AssertJ Documentation](https://assertj.github.io/doc/)
- [Hamcrest Tutorial](https://hamcrest.org/JavaHamcrest/tutorial)
- [Lombok Features](https://projectlombok.org/features/)
- [Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/)
- [Maven Surefire Report Plugin](https://maven.apache.org/surefire/maven-surefire-report-plugin/)
- [Maven Wrapper](https://maven.apache.org/wrapper/) — run Maven without a local installation
- [Gradle Java Plugin](https://docs.gradle.org/current/userguide/java_plugin.html)
- [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) — run Gradle without a local installation
- [Gradle Test Retry Plugin](https://github.com/gradle/test-retry-gradle-plugin)
- [TestNG Workshop](https://github.com/a-oleynik/testng-workshop) — companion TestNG examples
- [Selenium Example — JUnit 6 branch](https://github.com/a-oleynik/selenium-example/tree/junit6) — real-world Selenium framework using JUnit 6

[⬆ Back to Table of Contents](#-table-of-contents)

---

## 🔗 Useful Links

- [**Java Download**](https://www.oracle.com/java/technologies/downloads/)
- [**Maven Download**](https://maven.apache.org/download.cgi)
- [**Gradle Releases**](https://gradle.org/releases/)
- [**JUnit 5 & 6 Releases**](https://github.com/junit-team/junit5/releases)
- [**JUnit 4 Releases**](https://github.com/junit-team/junit4/releases)
- [**How to Install and Set Up Java on Windows, macOS, and Ubuntu (JDK, Maven, Gradle)**](https://medium.com/@andrei.oleynik/how-to-install-and-set-up-java-on-windows-macos-and-ubuntu-jdk-maven-and-gradle-728a732dd123)
- [**JUnit 6 Released — Clean-Up, Modernization & Minimal Disruption**](https://medium.com/@andrei.oleynik/junit-6-released-clean-up-modernization-minimal-disruption-d3ecf11b64ad)
- [**JUnit 6 from Scratch: What a Test Framework Actually Does**](https://medium.com/@andrei.oleynik/junit-6-from-scratch-6d4be3f04974)
- [**What Is a Test Fixture in JUnit, and Why Is @BeforeEach Not a Fixture?**](https://medium.com/@andrei.oleynik/what-is-a-test-fixture-in-junit-and-why-is-beforeeach-not-the-fixture-53f5c750270e)
- [**Maven Wrapper: Why You Need It and How to Use It**](https://medium.com/@andrei.oleynik/maven-wrapper-why-you-need-it-and-how-to-use-it-bfa7619078b6)
- [**Lombok Download**](https://projectlombok.org/download)
- [**IntelliJ Lombok Plugin**](https://plugins.jetbrains.com/plugin/6317-lombok)

[⬆ Back to Table of Contents](#-table-of-contents)

---

## ⭐ Found it useful?

If you found useful examples or information in this repository, please give it a ⭐
Your support helps the project reach more Java and QA engineers.

---

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

[⬆ Back to Table of Contents](#-table-of-contents)

---
