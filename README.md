# Login Automation Framework

## Overview
This project automates the login feature of the demo e-commerce website
[SauceDemo](https://www.saucedemo.com). It is built with Java, Selenium WebDriver
and TestNG, and follows the Page Object Model (POM) design pattern.

## Objective
To verify that a valid user can log in and that a wrong password shows an error message.

## Tech Stack
| Tool | Purpose |
|------|---------|
| Java | Programming language |
| Selenium WebDriver | Controls the browser |
| TestNG | Runs tests and checks results |
| Maven | Manages libraries and builds the project |
| Eclipse | IDE |
| Git and GitHub | Version control |

## Test Cases
| ID | Scenario | Test data | Expected result |
|----|----------|-----------|-----------------|
| TC01 | Valid login | standard_user / secret_sauce | URL contains "inventory" |
| TC02 | Invalid password | standard_user / wrong_password | Error contains "do not match" |

## Project Structure
```
LoginAutomation
├── src/test/java
│   ├── pages/LoginPage.java    (locators and actions)
│   └── tests/LoginTest.java    (test cases)
└── pom.xml                     (dependencies)
```

## How It Works
1. `@BeforeMethod` opens Chrome and loads the website.
2. The test calls `login()` from `LoginPage`.
3. An explicit wait waits for elements to be visible.
4. TestNG `Assert` compares the actual and expected result.
5. `@AfterMethod` closes the browser.

## Concepts Used
- **Page Object Model:** page details are kept separate from tests.
- **Encapsulation:** locators are private and used through public methods.
- **Explicit wait:** waits up to 10 seconds for a condition.

## How to Run
Requirements: JDK 17 or newer, Eclipse, Google Chrome, internet.

1. Clone: `git clone https://github.com/Anil564246/LoginAutomation.git`
2. Eclipse: File > Import > Maven > Existing Maven Projects
3. Right click the project > Maven > Update Project
4. Right click the project > Run As > Maven test

## Test Report
Open `target/surefire-reports/emailable-report.html` after the run.

## Future Improvements
- Data-driven tests with TestNG `@DataProvider`
- Cart and checkout tests
- Screenshot on test failure

## Author
Anil Prajapati