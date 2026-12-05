# Automated UI Tests for the "Pokemon Battle" Project

## Project Overview & Objective
Automate selected regression test scenarios using Selenium.

### ⚙️ Используемый стек:
| Python | PyCharm | Git | Selenium | Allure Report | Gitlab CI |
|--------|---------|-----|----------|---------------|-----------|
| <img height="50" src="media/python.png" width="50"/>  | <img height="50" src="media/pycharm.png" width="50"/>  |<img height="60" src="media/git.png" width="60"/>|<img height="55" src="media/selenium.png" width="55"/> | <img height="70" src="media/allurereport.png" width="70"/> | <img height="60" src="media/gitlab.png" width="60"/>

### 📄 Automated Test Cases (E2E Tests)
* Navigation from the home page to the trainer's profile (authenticated state)
* Navigation from the trainer's profile to the Premium subscription purchase page
* Verification of the "The Beginning of a Great Journey" achievement status
* Successful Premium subscription purchase
* Premium subscription cancellation
* Verification of Premium pricing based on subscription duration (longer subscriptions offer greater discounts)
* Payment card form validation
* Unsuccessful Premium subscription purchase

### 📄 Automated Test Cases (Screenshot Tests)
* Trainer statistics card
* Premium subscription duration selector: up to 30 days, 30–180 days, 180–365 days, and over 365 days
* Payment form: empty form, completed form, invalid card number, and invalid expiration date

### ✅ Expected Results
All tests should pass except:

* test_achievement_active

### 🗂️ Implementation Details
* Automated tests are implemented using Selenium WebDriver.
* Page Object Model (POM) design pattern is used.

### 📋 Installation
1. Create a Python virtual environment (Python 3.12+ recommended). `python -m venv venv`
2. Install dependencies. `pip install -r requirements.txt`
3. Configure environment variables. Create a `.env` file. You can use the provided `.env_template` file as a reference:

`cp .env_template .env`. Then configure the required environment variables.

### ▶️ Running Tests
<p> Run tests from the project root directory:

`pytest` </p>

### 🟢 Allure Reports
Test execution results can be visualized using Allure Reports:

<img height="350" src="media/allure3.png"/>
<img height="350" src="media/allure4.png"/>

### 🟠 CI/CD
The project includes GitLab CI/CD integration:

<p>Environment variables must be configured through the GitLab web interface before running the pipeline.</p>
<p>A merge request (MR) must be created to trigger the `linters` job.</p>
<img height="350" src="media/mrui.png"/>
