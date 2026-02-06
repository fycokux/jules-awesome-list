<p align="center">
  <img src="assets/jules-readme.png" alt="Jules Awesome List" width="600">
</p>

<div align="center">
  <h1>Awesome Jules Prompts 🌟</h1>
  <p>Curated prompts for Jules, an async coding agent from Google Labs.</p>
  <br>
  <a href="https://jules.google.com">Visit Jules</a> •
  <a href="#contributing">Contribute</a>
</div>

---

## Purpose

This repository is a curated collection of prompts designed to be used with Jules, an AI-powered coding assistant from Google Labs. The prompts cover a wide range of software development tasks, from everyday coding to debugging, documentation, and even fun, experimental projects. The goal of this collection is to provide developers with a starting point for interacting with Jules and to showcase the types of tasks it can help with.

**Note**: This repository does not contain any source code. It is a collection of prompts that are intended to be used with Jules.

## Setup

There is no special setup required to use these prompts. Simply copy a prompt from this README and paste it into your conversation with Jules.

## Usage

To use a prompt, follow these steps:

1.  Browse the table of contents to find a category that matches your needs.
2.  Locate a prompt that is relevant to your task.
3.  Copy the prompt.
4.  Paste the prompt into your conversation with Jules, replacing any placeholder text (e.g., `{a specific file}`) with the appropriate information for your project.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Everyday Dev Tasks](#everyday-dev-tasks)
- [Debugging](#debugging)
- [Documentation](#documentation)
- [Testing](#testing)
- [Package Management](#package-management)
- [AI-Native Tasks](#ai-native-tasks)
- [Context](#context)
- [Fun \& Experimental](#fun--experimental)
- [Start from Scratch](#start-from-scratch)
- [Contributing](#contributing)

---

## Everyday Dev Tasks

### Refactor a File

-   `// Refactor {a specific} file from {x} to {y}...`

    -   **Purpose**: This prompt is used to refactor a specific file from one coding style or pattern to another.
    -   **Parameters**:
        -   `{a specific}`: The file to be refactored.
        -   `{x}`: The current coding style or pattern.
        -   `{y}`: The desired coding style or pattern.
    -   **Expected Output**: The specified file will be refactored from style `x` to style `y`.

### Add a Test Suite

-   `// Add a test suite...`

    -   **Purpose**: This prompt is used to add a new test suite to a project.
    -   **Parameters**: None.
    -   **Expected Output**: A new test suite will be added to the project, with failing tests that can be used as a starting point for writing new tests.

### Add Type Hints

-   `// Add type hints to {a specific} Python function...`

    -   **Purpose**: This prompt is used to add type hints to a specific Python function.
    -   **Parameters**:
        -   `{a specific}`: The Python function to add type hints to.
    -   **Expected Output**: Type hints will be added to the specified Python function.

### Generate Mock Data

-   `// Generate mock data for {a specific} schema...`

    -   **Purpose**: This prompt is used to generate mock data for a specific schema.
    -   **Parameters**:
        -   `{a specific}`: The schema to generate mock data for.
    -   **Expected Output**: Mock data will be generated for the specified schema.

### Convert CommonJS to ES Modules

-   `// Convert these commonJS modules to ES modules...`

    -   **Purpose**: This prompt is used to convert CommonJS modules to ES modules.
    -   **Parameters**: None.
    -   **Expected Output**: The CommonJS modules in the project will be converted to ES modules.

### Convert Callbacks to Async/Await

-   `// Turn this callback-based code into async/await...`

    -   **Purpose**: This prompt is used to convert callback-based code to use `async/await`.
    -   **Parameters**: None.
    -   **Expected Output**: The callback-based code in the project will be converted to use `async/await`.

### Implement a Data Class

-   `// Implement a data class for this dictionary structure...`

    -   **Purpose**: This prompt is used to implement a data class for a specific dictionary structure.
    -   **Parameters**: None.
    -   **Expected Output**: A data class will be implemented for the specified dictionary structure.



## Debugging

### Fix an Error

-   `// Help me fix {a specific} error...`

    -   **Purpose**: This prompt is used to get help with fixing a specific error in the code.
    -   **Parameters**:
        -   `{a specific}`: The error message or a description of the error.
    -   **Expected Output**: Jules will provide a solution to the error, or ask for more information if the error is not clear.

### Performance Profiling

-   `// Why is {this specific snippet of code} slow?`

    -   **Purpose**: This prompt is used to get help with performance profiling a specific snippet of code.
    -   **Parameters**:
        -   `{this specific snippet of code}`: The code snippet to be profiled.
    -   **Expected Output**: Jules will provide a performance analysis of the code snippet, and suggest ways to improve its performance.

### Trace Undefined Values

-   `// Trace why this value is undefined...`

    -   **Purpose**: This prompt is used to trace why a specific value is `undefined`.
    -   **Parameters**: None.
    -   **Expected Output**: Jules will provide a trace of the code, showing how the value becomes `undefined`.

### Diagnose Memory Leaks

-   `// Diagnose this memory leak...`

    -   **Purpose**: This prompt is used to diagnose a memory leak in the code.
    -   **Parameters**: None.
    -   **Expected Output**: Jules will provide a memory analysis of the code, and suggest ways to fix the memory leak.

### Add Logging

-   `// Add logging to help debug this issue...`

    -   **Purpose**: This prompt is used to add logging to the code to help debug an issue.
    -   **Parameters**: None.
    -   **Expected Output**: Logging will be added to the code, which can be used to debug the issue.

### Find Race Conditions

-   `// Find race conditions in this async code`

    -   **Purpose**: This prompt is used to find race conditions in asynchronous code.
    -   **Parameters**: None.
    -   **Expected Output**: Jules will analyze the asynchronous code and identify any potential race conditions.

### Trace Execution Flow

-   `// Add print statements to trace the execution flow of this Python script...`

    -   **Purpose**: This prompt is used to add print statements to a Python script to trace its execution flow.
    -   **Parameters**: None.
    -   **Expected Output**: Print statements will be added to the Python script, which can be used to trace its execution flow.


## Documentation

### Write a README

-   `// Write a README for this project`

    -   **Purpose**: This prompt is used to generate a `README.md` file for a project.
    -   **Parameters**: None.
    -   **Expected Output**: A `README.md` file will be generated for the project, with a basic overview of the project, its purpose, and how to use it.

### Add Comments

-   `// Add comments to this code`

    -   **Purpose**: This prompt is used to add comments to a specific snippet of code.
    -   **Parameters**: None.
    -   **Expected Output**: Comments will be added to the code, explaining what the code does and how it works.

### Write API Docs

-   `// Write API docs for this endpoint`

    -   **Purpose**: This prompt is used to generate API documentation for a specific endpoint.
    -   **Parameters**: None.
    -   **Expected Output**: API documentation will be generated for the specified endpoint, including a description of the endpoint, its parameters, and its return value.

### Generate Sphinx-Style Docstrings

-   `// Generate Sphinx-style docstrings for this Python module/class/function...`

    -   **Purpose**: This prompt is used to generate Sphinx-style docstrings for a specific Python module, class, or function.
    -   **Parameters**: None.
    -   **Expected Output**: Sphinx-style docstrings will be generated for the specified Python module, class, or function.



## Testing

### Add Integration Tests

-   `// Add integration tests for this API endpoint`

    -   **Purpose**: This prompt is used to add integration tests for a specific API endpoint.
    -   **Parameters**: None.
    -   **Expected Output**: Integration tests will be added for the specified API endpoint.

### Mock Fetch

-   `// Write a test that mocks fetch`

    -   **Purpose**: This prompt is used to write a test that mocks the `fetch` function.
    -   **Parameters**: None.
    -   **Expected Output**: A test will be written that mocks the `fetch` function, which can be used to test code that makes HTTP requests.

### Convert Mocha to Jest

-   `// Convert this test from Mocha to Jest`

    -   **Purpose**: This prompt is used to convert a test from Mocha to Jest.
    -   **Parameters**: None.
    -   **Expected Output**: The specified test will be converted from Mocha to Jest.

### Generate Property-Based Tests

-   `// Generate property-based tests for this function`

    -   **Purpose**: This prompt is used to generate property-based tests for a specific function.
    -   **Parameters**: None.
    -   **Expected Output**: Property-based tests will be generated for the specified function, which can be used to test the function with a wide range of inputs.

### Simulate Slow Network Conditions

-   `// Simulate slow network conditions in this test suite`

    -   **Purpose**: This prompt is used to simulate slow network conditions in a test suite.
    -   **Parameters**: None.
    -   **Expected Output**: The test suite will be run with simulated slow network conditions, which can be used to test how the code behaves in a real-world environment.

### Ensure Backward Compatibility

-   `// Write a test to ensure backward compatibility for this function`

    -   **Purpose**: This prompt is used to write a test to ensure backward compatibility for a specific function.
    -   **Parameters**: None.
    -   **Expected Output**: A test will be written to ensure backward compatibility for the specified function, which can be used to prevent breaking changes in the future.

### Mock External API Calls

-   `// Write a Pytest fixture to mock this external API call...`

    -   **Purpose**: This prompt is used to write a Pytest fixture to mock an external API call.
    -   **Parameters**: None.
    -   **Expected Output**: A Pytest fixture will be written to mock the specified external API call, which can be used to test code that relies on external APIs.



## Package Management

### Upgrade Linter

-   `// Upgrade my linter and autofix breaking config changes`

    -   **Purpose**: This prompt is used to upgrade the linter and autofix any breaking config changes.
    -   **Parameters**: None.
    -   **Expected Output**: The linter will be upgraded, and any breaking config changes will be autofixed.

### Show Changelog

-   `// Show me the changelog for React 19`

    -   **Purpose**: This prompt is used to show the changelog for a specific package.
    -   **Parameters**:
        -   `React 19`: The package and version to show the changelog for.
    -   **Expected Output**: The changelog for the specified package and version will be shown.

### Remove Unused Dependencies

-   `// Which dependencies can I safely remove?`

    -   **Purpose**: This prompt is used to identify and remove unused dependencies from a project.
    -   **Parameters**: None.
    -   **Expected Output**: A list of unused dependencies will be shown, which can then be safely removed.

### Check Package Maintenance

-   `// Check if these packages are still maintained`

    -   **Purpose**: This prompt is used to check if a list of packages are still maintained.
    -   **Parameters**: None.
    -   **Expected Output**: A report will be generated, showing which of the specified packages are still maintained and which are not.

### Set Up Auto-Updates

-   `// Set up Renovate or Dependabot for auto-updates`

    -   **Purpose**: This prompt is used to set up Renovate or Dependabot for auto-updates.
    -   **Parameters**: None.
    -   **Expected Output**: Renovate or Dependabot will be set up for the project, which will automatically create pull requests to update the project's dependencies.



## AI-Native Tasks

### Analyze Repo and Generate Feature Ideas

-   `// Analyze this repo and generate 3 feature ideas`

    -   **Purpose**: This prompt is used to analyze a repository and generate feature ideas.
    -   **Parameters**: None.
    -   **Expected Output**: A list of three feature ideas will be generated for the repository.

### Identify Tech Debt

-   `// Identify tech debt in this file`

    -   **Purpose**: This prompt is used to identify technical debt in a specific file.
    -   **Parameters**: None.
    -   **Expected Output**: A list of technical debt in the specified file will be identified.

### Find Duplicate Logic

-   `// Find duplicate logic across files`

    -   **Purpose**: This prompt is used to find duplicate logic across files.
    -   **Parameters**: None.
    -   **Expected Output**: A list of duplicate logic across files will be identified.

### Cluster Related Functions and Suggest Refactors

-   `// Cluster related functions and suggest refactors`

    -   **Purpose**: This prompt is used to cluster related functions and suggest refactors.
    -   **Parameters**: None.
    -   **Expected Output**: A list of related functions will be clustered, and refactors will be suggested.

### Scope Issue

-   `// Help me scope this issue so Jules can solve it`

    -   **Purpose**: This prompt is used to get help with scoping an issue so that Jules can solve it.
    -   **Parameters**: None.
    -   **Expected Output**: Jules will help to scope the issue, and provide a clear and concise description of the problem.

### Convert Function to Reusable Plugin/Module

-   `// Convert this function into a reusable plugin/module`

    -   **Purpose**: This prompt is used to convert a function into a reusable plugin or module.
    -   **Parameters**: None.
    -   **Expected Output**: The specified function will be converted into a reusable plugin or module.

### Refactor for Parallel Processing

-   `// Refactor this Python function to be more amenable to parallel processing (e.g., using multiprocessing or threading)...`

    -   **Purpose**: This prompt is used to refactor a Python function to be more amenable to parallel processing.
    -   **Parameters**: None.
    -   **Expected Output**: The specified Python function will be refactored to be more amenable to parallel processing.



## Context

### Write a Status Update

-   `// Write a status update based on recent commits`

    -   **Purpose**: This prompt is used to write a status update based on recent commits.
    -   **Parameters**: None.
    -   **Expected Output**: A status update will be written, summarizing the recent commits to the repository.

### Summarize Changes

-   `// Summarize all changes in the last 7 days`

    -   **Purpose**: This prompt is used to summarize all changes in the last 7 days.
    -   **Parameters**: None.
    -   **Expected Output**: A summary of all changes in the last 7 days will be generated.



## Fun & Experimental

### Add a Confetti Animation

-   `// Add a confetti animation when {a specific} action succeeds`

    -   **Purpose**: This prompt is used to add a confetti animation when a specific action succeeds.
    -   **Parameters**:
        -   `{a specific}`: The action that should trigger the confetti animation.
    -   **Expected Output**: A confetti animation will be added to the UI, which will be triggered when the specified action succeeds.

### Inject a Developer Joke

-   `// Inject a developer joke when {a specific} build finishes`

    -   **Purpose**: This prompt is used to inject a developer joke when a specific build finishes.
    -   **Parameters**:
        -   `{a specific}`: The build that should trigger the joke.
    -   **Expected Output**: A developer joke will be injected into the build output when the specified build finishes.

### Build a Mini CLI Game

-   `// Build a mini CLI game that runs in the terminal`

    -   **Purpose**: This prompt is used to build a mini CLI game that runs in the terminal.
    -   **Parameters**: None.
    -   **Expected Output**: A mini CLI game will be built, which can be run in the terminal.

### Add a Dark Mode Easter Egg

-   `// Add a dark mode Easter egg to this UI`

    -   **Purpose**: This prompt is used to add a dark mode Easter egg to a UI.
    -   **Parameters**: None.
    -   **Expected Output**: A dark mode Easter egg will be added to the UI, which will be triggered by a specific user action.

### Turn a Tool into a GitHub App

-   `// Turn this tool into a GitHub App`

    -   **Purpose**: This prompt is used to turn a tool into a GitHub App.
    -   **Parameters**: None.
    -   **Expected Output**: The specified tool will be turned into a GitHub App, which can be installed on GitHub repositories.

## Start from Scratch

### Understand a Repo

-   `// What's going on in this repo?`

    -   **Purpose**: This prompt is used to get an overview of a repository.
    -   **Parameters**: None.
    -   **Expected Output**: An overview of the repository will be generated, including its purpose, the technologies it uses, and how to get started with it.

### Initialize a New Express App

-   `// Initialize a new Express app with CORS enabled`

    -   **Purpose**: This prompt is used to initialize a new Express app with CORS enabled.
    -   **Parameters**: None.
    -   **Expected Output**: A new Express app will be initialized, with CORS enabled.

### Set Up a Monorepo

-   `// Set up a monorepo using Turborepo and PNPM`

    -   **Purpose**: This prompt is used to set up a monorepo using Turborepo and PNPM.
    -   **Parameters**: None.
    -   **Expected Output**: A monorepo will be set up, using Turborepo and PNPM.

### Bootstrap a Python Project

-   `// Bootstrap a Python project with Poetry and Pytest`

    -   **Purpose**: This prompt is used to bootstrap a Python project with Poetry and Pytest.
    -   **Parameters**: None.
    -   **Expected Output**: A new Python project will be bootstrapped, using Poetry for dependency management and Pytest for testing.

### Create a Starter Template for a Chrome Extension

-   `// Create a starter template for a Chrome extension`

    -   **Purpose**: This prompt is used to create a starter template for a Chrome extension.
    -   **Parameters**: None.
    -   **Expected Output**: A starter template for a Chrome extension will be created, which can be used as a starting point for developing a new extension.

### Build a Web Scraper

-   `// I want to build a web scraper—start me off`

    -   **Purpose**: This prompt is used to get started with building a web scraper.
    -   **Parameters**: None.
    -   **Expected Output**: A basic web scraper will be built, which can be used as a starting point for developing a more advanced scraper.



## Contributing

Your contributions are welcome! Add new prompts, fix formatting, or suggest categories.

- 📄 [Contributing Guide](contributing.md)
- 🪄 Open a [Pull Request](https://github.com/YOUR_REPO/pulls)
