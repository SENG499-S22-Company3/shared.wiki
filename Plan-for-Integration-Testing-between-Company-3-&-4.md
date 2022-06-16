# Overview

This wiki document outlines the strategy and tools which we plan to use to integrate our functionalities between company 3 and 4. These include integrating at both a sub-team level, e.g. algorithm 2 teams from both companies, and a company-wide level (validating end-to-end behavior is the same in both companies' solution. Our proposal (as company 3) is to use a **test-driven approach to validate interoperability of our components**. If we validate our interoperability, this is an indication that we can **plug-and-play our components with minimal issues**.

# Testing Strategy

There are a couple of strategies we came up with in company 3 to test our functionality. Both revolve around **having a single, shared git repository where we pull tests and run them in our CI/CD workflow**. For example, we can 

# Tools

We've looked at a few options which could work, and some that turned out to not be possible without spending money to have the necessary number of team members:
* **Postman**: Suggested as their test collections (https://www.postman.com/use-cases/api-testing-automation/) are geared specifically to testing APIs (REST and GraphQL). However, they are limited to 3 team members per team, so we would have to store duplicates of our tests, and we must store test collections on Postman, cannot pull it from the shared repository.
* **TypeScript and Jest**: Aomi working on a proof-of-concept which runs as follows: Github Actions pulls docker images from all the modules (front-end, back-end, algorithm 1, algorithm 2), and executes tests written in TypeScript. Same functionality as Postman, and we do not need any additional accounts. 

# Shared Repository

# Discussion Points

* Do we want to have a shared repo for tests (maybe this one) to store tests?
* What frequency would we want to execute tests on each of our ends? Do we want to have one centralized Github action for both companies?
* Do we want to test our plug-and-play functionality actively? Or should we pull the integration tests and run them on each of our company's platforms, and report back the results if any tests fail?