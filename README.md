# Using Playwright API Test Automation Assignment

This project demonstrates automated API testing using **Playwright**. It covers positive, negative, and edge cases for the provided public APIs.

##  Setup Instructions
1. **Prerequisites**: Ensure have [Node.js](https://nodejs.org/) installed (v18 or higher).
2. **Test**: Extract the project files into a folder.
3. **Install Dependencies**: Open terminal in the project folder and run:
Terminal
   npm install

##  Steps to Execute Tests
npx playwright test
npx playwright show-report


## Testing Approach

Tool Selection: Used Playwright for API testing and execution.

Coverage:

Positive Testing: Verified successful data retrieval (GET) and data creation (POST).

Status Validations: Checked for correct HTTP status codes (200, 201).

Payload Integrity: Validated that the response body contains expected fields like id and name.

Edge Case Testing: Specifically tested for non-existing resources to ensure the API correctly returns 404 Not Found.

Structure: Followed a clean directory structure with descriptive test names for better readability.


### At the end: GitHub (Steps to Push)
1.  GitHub(https://github.com/) New Repository
2.  `playwright-api-assignment` and **Create** 

Terminal

git init
git add .
git commit -m "API tests and documentation"
git branch -M main
git remote add origin [https://github.com/sohelma/Test-Automation]
git push -u origin main


https://github.com/sohelma/Test-Automation