## Objective for Testing

The goal of testing is to guarantee that the software is dependable, efficient, and meets the user's needs. Preventing faults is an important aspect of the testing process. If faults are not addressed, they might develop into errors or bugs in the final product, causing serious problems.

Different methodologies employed: 

1. Exploratory testing

2. CircleCI

3. Cypress e2e

## 1. Exploratory Testing:

Exploratory testing is a method of software testing in which testers explore the software application without predefined test cases. Rather than following a script, testers use their domain knowledge and ingenuity to discover flaws by engaging with the system interactively.

### Benefits of Exploratory Testing:

1. Flexibility: Testers can respond to changing requirements and unanticipated behaviors in real time.

2. Efficiency: The dynamic nature of testing allows for the rapid detection of errors and difficulties.

3. Creativity: Testers can investigate different scenarios and edge cases that scripted tests may not cover.

4. Insightful Feedback: Offers useful insights into the system's behavior and usability, hence improving overall quality.

### Approach to Exploratory Testing:

1. Understanding the system: Familiarize myself with the project's specifications, user stories, and acceptance criteria.

2. Exploration Strategy: Determine whether sections of the program are prone to flaws or crucial to the user experience.

3. Set up the testing environment so that it roughly resembles the production environment.

4. Test Case Design: Create a preliminary sketch of test scenarios to guide testing, but leave room for experimentation.

5. Execution and Adaptation: Start testing and keep adjusting test cases based on real-time feedback and observations.

6. Documentation: Keep track of any results, issues, or insights that arise during testing for future reference and analysis.

### Notable Findings and Insights:

1. User Interface issues: We discovered inconsistencies in UI components across different browsers, which could lead to usability concerns for end users.
2. Turning on dark mode changes the 'Welcome to Recipeek' font color as well.
3. On searching for any recipe, instructions are not visible.[Resolved]
4. Page routing: Cannot access the homepage when on the login page or registration page.[Resolved] 

## 2. CircleCI Integration

### Overview of CircleCI: 

CircleCI is a popular CI/CD platform that automates software build, testing, and deployment processes. It works with source code repositories to automatically trigger workflows when code changes are recognized, allowing teams to maintain a quick and dependable development cycle.

### Setting up CIrcleCI:

1. Project Configuration: Begin by creating a config.yml file in the root directory of your project. This file contains instructions for CircleCI on how to build, test, and deploy your project.

2. Repository Inetgration: Connect CircleCI to your project's repository (e.g., GitHub, Bitbucket). This enables CircleCI to access your codebase and start builds depending on commits or pull requests.

3. Workflow Definition: Workflows can be defined in the config.yml file to indicate the order of steps that will be executed during the CI/CD process. Workflows may comprise developing the project, performing tests, and deploying to staging or production environments.

4. Environment Configuration: Set CircleCI to use the environment variables, dependencies, and tools required to build and test your project. This maintains consistency between local development environments and the CI environment.

5. Version Control Integration: Use CircleCI's version control integration to monitor changes to the config.yml file and ensure that any updates are reflected in the CI/CD pipeline.

## 3. Cypress E2E Testing:

Cypress is a modern JavaScript-based end-to-end testing framework that lets developers define, execute, and debug tests right in the browser. It provides numerous benefits for E2E testing:

1. Fast and Reliable: Cypress offers quick test execution speeds and consistent results, making it ideal for CI/CD pipelines and short development cycles.

2. Easy Setup: Cypress is simple to install and requires few dependencies.

3. Powerful API:Cypress provides a powerful API for interacting with web elements, making it simple to replicate user interactions and validate application behavior.

4. Real-time Debugging: Cypress's built-in test runner enables developers to debug tests in real-time, allowing for faster issue discovery and resolution.

### Writing and structuring E2E tests using Cypress:

1. Test Organization: Divide your tests into logical suites based on distinct functionality or user journeys in the application.

2. The Describe-It Pattern: Define test suites and individual test cases using Cypress's describe and it functions.

3. Reusable Commands: Create custom commands or helper functions to encapsulate repetitive actions and assertions, improving code reusability and maintenance.

4. Assertions: To verify expected outcomes and application states, use Cypress' built-in assertion library or a popular assertion library like Chai.

### Testing Results and Reporting

Tracking and reporting test results:

1. Test Execution Logs: Used Cypress's built-in logging functionality to collect detailed information about test execution, including test results, assertions, and error messages.

2. CI/CD Integration: We integrated Cypress with our CI/CD pipeline (such as CircleCI) to run tests automatically when code changes and generate test reports as artifacts.

3. Custom Reporting: We used bespoke reporting tools to aggregate test results and provide insights into test coverage, pass/fail rates, and execution patterns.

### Advantages of Test Reporting:

1. Visibility: Test reports and dashboards allow stakeholders to see test results and track the health of the application's test suite.

2. Data-Driven Decisions: Test reports provide meaningful information that can help guide decision-making processes, such as identifying regions of the application with low test coverage or frequent test failures.

3. Continuous Improvement: By reviewing test results and spotting patterns or trends, teams can continuously improve their testing processes and raise the overall quality of the software product.


### Additional Resources:
1. https://docs.cypress.io/guides/end-to-end-testing/writing-your-first-end-to-end-test
2. https://circleci.com/docs/