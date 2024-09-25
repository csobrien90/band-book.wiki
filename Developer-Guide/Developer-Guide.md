## Table of Contents

## Introduction

This document provides a guide for developers who are interested in contributing to the Band Book project. It covers the development environment setup, development workflow, code style guide, and resources for developers.

## Development Environment Setup


## Development Workflow



## Code Style Guide

Code formatting should be consistent across the codebase. The following language-based naming conventions should be followed.

### Naming Conventions

Variables, functions, files, and other identifiers should be named in a way that is descriptive, easy to understand, and consistent with the rest of the codebase. 

- **JavaScript**: Use camelCase for variables/functions and PascalCase for classes. Files should be named based on the convention of their exported content (e.g. `MyClass.js` for a class named `MyClass`, `functions.js` for a file exporting a function named `myFunction()`).
- **HTML/CSS**: Use kebab-case for class names and IDs in HTML and CSS. Class names should be descriptive and concise.
- **Markdown**: No markdown files should be added to the band-book repository. Files added to this wiki repository should follow the existing structure (e.g. `Category-Name/Category-Name.md` for the home page, `Category-Name/Sub-Page.md`, `Category-Name/Sub-Category-Name/Sub-Category-Name.md`, etc.)

### Code Formatting

- **JavaScript**: Use 2-space tabs for indentation. Semicolons are not required at the end of statements. Use `const` for variables that do not need to be reassigned, and `let` for variables that do need to be reassigned. Use arrow functions for anonymous functions. Use `import` and `export` for module imports and exports.
- **CSS**: Use 2-space tabs for indentation. Nest selectors to scope styles. Use a new line for each declaration but not for each selector. Keep things as modern as possible:
	- prefer `Grid` over `Flexbox`
	- use CSS variables where possible
	- use `rem` units for font sizes
	- observe and adhere to the modular infrastructure and import cascade in `styles.css`
- **HTML (and HTML in JS)**: Use 2-space tabs for indentation. Use semantic HTML elements where possible/applicable.


## Resources
