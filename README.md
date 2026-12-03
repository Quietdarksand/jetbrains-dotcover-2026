<h1 align="center">Jetbrains Dotcover 2026 - .NET Code Coverage Analysis Tool on Windows 10/11</h1>

<p align="center"><i>Jetbrains Dotcover 2026 is a code coverage tool for .NET developers working in Visual Studio on Windows. It shows which parts of an application are actually exercised by unit tests, so teams can see where their test suite is thin and where it is thorough.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Dotcover 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://quietdarksand.github.io/jetbrains-dotcover-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jetbrains Dotcover 2026

Jetbrains Dotcover 2026 is a .NET code coverage and continuous testing tool from JetBrains, built to run inside Visual Studio as an extension and alongside the JetBrains Rider ecosystem. Unlike general-purpose test runners, it focuses specifically on measuring coverage: it instruments assemblies, runs unit tests, and reports exactly which lines, statements, branches, and methods were hit. That single-purpose design is what separates it from tools that treat coverage as a side output of a broader test pipeline.

The program was built for the everyday workflow of a .NET developer on Windows: openings a solution in Visual Studio, running MSTest, NUnit, or xUnit tests, and checking coverage without leaving the IDE. It also works from the command line through its console runner, so the same measurement can be reproduced on a build server or CI agent. On a typical machine it sits beside Visual Studio, the .NET SDK, and the project's test framework, feeding coverage results back into the same windows developers already use.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1903 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280 x 720 | 1920 x 1080 or higher |
| Storage | 2 GB free space | 5 GB free on an SSD |
| IDE and runtime | Visual Studio 2019, .NET Framework 4.6.2 | Visual Studio 2022, .NET 8 SDK |

## What It Does

* Instruments .NET assemblies and records which lines, statements, branches, and methods are executed when tests run.
* Runs unit tests from MSTest, NUnit, and xUnit directly inside Visual Studio and attaches a coverage snapshot to the result.
* Highlights covered and uncovered code in the editor with color markers in the gutter after a coverage run.
* Generates coverage reports in HTML, XML, JSON, and SonarQube formats for sharing with a team or build pipeline.
* Tracks coverage continuously as you edit, re-running affected tests and updating the markers without a manual restart.
* Merges coverage from several test sessions or separate assemblies into a single combined report.
* Applies coverage filters so generated code, test assemblies, and third-party libraries can be excluded from the totals.

## Why It's Useful

A large .NET solution can have thousands of tests, and passing tests alone do not tell you whether the important code is actually being exercised. Without coverage numbers, a team can ship a feature whose new branch logic was never run by a single test. Dotcover 2026 turns that guesswork into a line-by-line picture, so you can look at a method and see that its error path has never been touched.

The gutter highlighting is the part most developers notice first. Instead of reading a report after the fact, you see the covered and uncovered lines while you are still editing the file, and you can jump straight to the tests for the code that is showing red. That shortens the loop between writing a test and confirming it reaches the code it was meant to reach.

For teams, the report export and console runner matter as much as the IDE view. A nightly build can run coverage, fail the pipeline if a threshold drops, and publish an HTML report that reviewers can open without installing anything. That keeps coverage a shared number rather than one developer's local opinion, and it catches regressions in test quality the same way a build catches compile errors.

## Getting Started

1. Download the Dotcover 2026 installer from the JetBrains website and run it, then restart Visual Studio so the extension loads.
2. Open your solution in Visual Studio, then open **Extensions > Dotcover > Coverage Options** and confirm the test framework your project uses is detected.
3. In **Coverage Options > Filters**, add exclusions for generated code and third-party assemblies so they do not skew the totals.
4. In the Unit Test Explorer, right-click your test project and choose **Cover with DotCover** to run the suite and collect the first snapshot.
5. Open the Coverage Results window, expand the assembly tree, and double-click a method to see its covered and uncovered lines in the editor.

## Common Tasks

**Measure coverage for one test project.** In the Unit Test Explorer, right-click the project and select Cover with DotCover. When the run finishes, the Coverage Results window opens with per-assembly totals and the gutter markers refresh in the editor.

**Exclude generated code from the numbers.** Open Extensions > Dotcover > Coverage Options, switch to the Filters tab, and add the namespace or assembly pattern. The next coverage run recalculates totals without those files.

**Export a report for the build server.** Use the dotCover console runner with the `report` command, specify the snapshot file and the output format, and point the output path at your artifacts folder. The generated HTML or XML report can be published directly from the pipeline.

**Combine coverage from two test runs.** Run the console runner twice with the same output snapshot path and the `merge` option enabled. The resulting snapshot holds the union of both sessions, so integration and unit coverage end up in one report.

## FAQ

### Does Dotcover 2026 work with .NET 8 and later?
Yes. The 2026 release supports modern .NET target frameworks including .NET 8, alongside .NET Framework projects, as long as the matching SDK is installed on the machine.

### Can I run coverage without opening Visual Studio?
Yes. The bundled console runner executes the same instrumentation and reporting from a command prompt, which is how most CI pipelines use it.

### How does continuous testing differ from a normal coverage run?
Continuous testing watches the solution for file changes and re-runs only the affected tests after each save, updating coverage markers as it goes. A normal run covers the whole suite on demand.

### Can coverage thresholds fail a build?
Yes. The console runner accepts a minimum coverage percentage, and the process returns a non-zero exit code when the result falls below it, which a build server can treat as a failure.

## Notes

JetBrains, DotCover, and Rider are trademarks of JetBrains s.r.o. This page describes the 2026 release for Windows and is not affiliated with or endorsed by JetBrains. Visual Studio is a trademark of Microsoft Corporation.