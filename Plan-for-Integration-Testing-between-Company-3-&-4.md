# Overview

This wiki document outlines the strategy and tools which we plan to use to integrate our functionalities between company 3 and 4. These include integrating at both a sub-team level, e.g. algorithm 2 teams from both companies, and a company-wide level (validating end-to-end behavior is the same in both companies' solution. Our proposal (as company 3) is to use a **test-driven approach to validate interoperability of our components**. If we validate our interoperability, this is an indication that we can **plug-and-play our components with minimal issues**.

# Testing Strategy

There are a couple of strategies we came up with in company 3 to test our functionality. Both revolve around **having a single, shared git repository where we pull tests and run them in our CI/CD workflow**. For example, we can 

# Tools

We've looked at a few options which could work, and some that turned out to not be possible without spending money to have the necessary number of team members:
* **Postman**: Suggested as their test collections (https://www.postman.com/use-cases/api-testing-automation/) are geared specifically to testing APIs (REST and GraphQL). However, they are limited to 3 team members per team, so we would have to store duplicates of our tests, and we must store test collections on Postman, cannot pull it from the shared repository.
* **TypeScript and Jest**: Aomi working on a proof-of-concept which runs as follows: Github Actions pulls docker images from all the modules (front-end, back-end, algorithm 1, algorithm 2), and executes tests written in TypeScript. Same functionality as Postman, and we do not need any additional accounts. See POC here: https://github.com/SENG499-S22-Company3/shared/tree/aomi/feat/testing-infra 
* **Heroku Staging Environment**: On top of a production environment which we already have, we can add a staging environment where we can execute API integration tests. We would have to still pull tests from Github, and find a way to execute them on the endpoints. Even if we go with another solution, good idea to have a staging environment anyways.

![Integration Testing Diagram](https://github.com/SENG499-S22-Company3/shared/blob/main/images/integration-test-diagram.png)

# Proposed Strategy

We could have a repository (maybe this one or something company 4 creates), which is used to store all our integration tests, both company-wide and sub-team level. **Current strategy for company 3:** We can pull the code from the shared repository into Github Actions, pull docker images, run tests within the CI worker, run tests within the CI worker,  and report results. This could be scheduled to be a nightly build as we do not want to use up our free Github Actions CI time. There are 2 ways that we've thought of that we could conduct the test themselves:

1. **Actively hit end-points of our company as well as the other company's modules:** See image below. This execute tests on all possible execution paths, and would directly evaluate whether our plug-and-play works. Pros: directly validate interoperability, thorough, Cons: Probably takes more time, how do we handle services being down?, we might be out-of-sync at times on features we are developing.

2. **Pull test code and only execute on our company's modules:** This does not test execution paths between companies but only within our company. The idea is if our tests pass on both sides separately, then this means that if we swapped out components then it would still work without issues. Testing could be done with the plug-and-play and incorporate test cases if issues occur.

# How is plug-and-play going to actually work?

To me it looks like since all our components are on Heroku, then the only thing we need to do is to direct the requests to the appropriate endpoint URLs. Something like adding environment variables, like `API_URL` into each module should be sufficient to actively change endpoint URL at runtime.

# Discussion Points

* Do we want to have a shared repo for tests (maybe this one) to store tests?
* What frequency would we want to execute tests on each of our ends? Do we want to have one centralized Github action for both companies?
* Do we want to test our plug-and-play functionality actively? Or should we pull the integration tests and run them on each of our company's platforms, and report back the results if any tests fail?