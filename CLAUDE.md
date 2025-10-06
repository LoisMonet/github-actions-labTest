# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitHub Actions lab project for learning and testing CI/CD workflows. The codebase is a minimal Node.js project with Jest testing configured to demonstrate GitHub Actions integration.

## Commands

### Testing
- Run tests: `npm test`
- Tests are powered by Jest (v30.2.0)

### Development
- Install dependencies: `npm install`
- No build step required (this is a simple CommonJS project)

## GitHub Actions

The project includes a CI pipeline ([.github/workflows/ci.yml](.github/workflows/ci.yml)) that:
- Triggers on push and pull_request events
- Runs on ubuntu-latest
- Uses Node.js version 24
- Installs dependencies and runs tests

## Project Structure

- [sum.js](sum.js) - Simple utility function for addition
- [sum.test.js](sum.test.js) - Jest test file for the sum function
- Module system: CommonJS (`module.exports`, `require()`)
