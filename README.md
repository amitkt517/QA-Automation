# Janitri QA Internship - Login Page Automation (POM, Java, Selenium, TestNG)

## Project contents
- `pom.xml` - Maven config with Selenium, TestNG, WebDriverManager
- `src/main/java/com/janitri/pages/LoginPage.java` - Page Object Model class for Login page
- `src/test/java/com/janitri/tests/BaseTest.java` - Browser setup / teardown
- `src/test/java/com/janitri/tests/LoginTest.java` - TestNG tests for login scenarios
- `testng.xml` - TestNG suite file
- `Manual_TestCases.xlsx` - Manual test cases for the Janitri dashboard login page

## How to run
1. Ensure Java 11+ and Maven are installed.
2. Clone or extract the project.
3. From project root, run:
   ```
   mvn clean test
   ```
4. Tests use WebDriverManager to automatically download the ChromeDriver.

## Notes
- The sample tests are written without valid credentials and focus on UI and negative flows.
- ChromeOptions disables notifications and handles permission requests at browser level.
