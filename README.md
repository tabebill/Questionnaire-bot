# Google Form Automator / Questionnaire Bot

This project contains a Python script (`iterate-agent.py`) that uses Selenium WebDriver to automate filling out and submitting a Google Form repeatedly with random answers.

## Features
- Fully automates submitting responses to a Google Form.
- Dynamically scrolls and clicks material UI labels and radio/checkbox options.
- Generates random answers for multiple-choice, checkbox, and text fields. 
- Avoids basic bot detection mechanisms (`AutomationControlled` flags).
- Randomizes delays between submissions to mimic human behavior.

## Prerequisites
- **Python 3.7+**
- **Google Chrome** browser installed.
- (Selenium will automatically download the correct ChromeDriver in newer versions, but if you're on older versions, ensure your ChromeDriver matches your browser version).

## Setup Instructions

### 1. Create a Virtual Environment
It's recommended to run this in a Python virtual environment to avoid dependency conflicts. We have a `.venv` generated, but if you were doing this from scratch:
```bash
python3 -m venv .venv
```

### 2. Activate the Environment
- On **macOS/Linux**:
  ```bash
  source .venv/bin/activate
  ```
- On **Windows**:
  ```bash
  .venv\Scripts\activate
  ```

### 3. Install Dependencies
Install the required packages using the `requirements.txt` file:
```bash
pip install -r requirements.txt
```

## Configuration

If you want to customize the bot's behavior, you can edit the `iterate-agent.py` script:

1. **Target Form URL**:
   In `fill_form()`, modify `form_url` to point to your desired Google Form.
2. **Number of Submissions**:
   In `main()`, locate `target_submissions = 10` and change `10` to your desired number of total submissions.
3. **Headless Mode (Background)**:
   In `create_driver()`, you can uncomment `chrome_options.add_argument('--headless')` if you prefer the browser does not visibly open on your screen.

## Usage

Ensure your virtual environment is activated, then run the script:

```bash
python iterate-agent.py
```

To stop the recurring submissions early at any point, simply press `Ctrl + C` in your terminal.

## Disclaimer
This script is provided for educational and testing purposes only. Submitting large volumes of spam to a form violates Google's Terms of Service and might lead to IP-based limitations or blocks.
