## Table of Contents

## Introduction

This document provides a guide for developers who are interested in contributing to the Band Book project. It covers the development environment setup, development workflow, code style guide, and resources for developers.

## Development Environment Setup

Getting started with development on the Band Book project is quick and easy. Simply clone this repository and open the index.html file in your browser to view the project. Alternatively, you can use a local development server to serve the index file (I use the Live Server extension in VSCode).

If you are really trying to help out, you may need the additional dependent repositories (band-book.wiki, bb-feedback-function, bb-admin-dashboard). These dependent repositories are not required for development on the Band Book project. You do not need to ever look at those; but, if you do, you can clone them into the root directory of this repository and they will be ignored by the .gitignore file.


## Development Workflow

The project management and development workflow for the Band Book project is based on the GitHub flow model:

1. Find an issue to work on in this repository's [Issues tab](https://github.com/csobrien90/band-book/issues) or create a new issue for a feature or bug fix.
2. Fork the repository to your GitHub account.
3. Create a new branch for your work based on the `main` branch.
4. Make your changes and commit them to your branch.
5. Push your branch to your fork on GitHub.
6. Create a pull request from your branch to the `main` branch of this repository.
7. Wait for feedback and approval on your pull request.
8. Once approved, your changes will be merged into the `main` branch.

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

- GitHub Flow: https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project