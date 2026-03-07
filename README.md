# Python Prompt Homework Template
Please work on : `prompt.txt`

## Purpose:

This assignment teaches you to write clear, precise natural language prompts that can instruct an AI to generate correct Python code. Instead of writing code directly, you will describe *what* the program should do in plain language.

이 과제는 AI에게 올바른 Python 코드를 생성하도록 지시할 수 있는 명확하고 정확한 자연어 프롬프트 작성법을 가르칩니다. 코드를 직접 작성하는 대신, 프로그램이 *무엇을* 해야 하는지 자연어로 설명합니다.

## Description:

* Write a natural language prompt in `prompt.txt` that describes the Python program you want to create.
* Your prompt must NOT contain any Python code. If code is detected, the submission will be rejected.
* An AI will generate Python code based on your prompt, and the generated code will be tested automatically.

* `prompt.txt` 파일에 생성하고자 하는 Python 프로그램을 설명하는 자연어 프롬프트를 작성하세요.
* 프롬프트에 Python 코드가 포함되어서는 안 됩니다. 코드가 감지되면 제출이 거부됩니다.
* AI가 프롬프트를 기반으로 Python 코드를 생성하고, 생성된 코드가 자동으로 테스트됩니다.

## Instructions:

1. Open `prompt.txt` and write your natural language description.
2. `classroom.yml` file is at `.github/workflows/` folder. `.github` folder is hidden on the Linux operating system but will be visible on the Github repository.
3. Please set `vars.PYTHON_GRADER_URL` in the repository settings (Settings > Secrets and Variables > Actions > Variables) to your grader image.
4. Set your AI feedback natural language in `classroom.yml`.

## Example Prompts:

* **Good prompt** (natural language description):
```
Write a Python program that asks the user for their name using input(),
then prints "Hello, " followed by the name they entered.
```

* **Bad prompt** (contains code — will be rejected):
```
name = input("Enter name: ")
print("Hello, " + name)
```

* **Bad prompt** (too vague):
```
Make a program
```

## Tips:

* Be specific about input and output formats.
* Mention which Python built-in functions should be used (e.g., `input()`, `print()`).
* Describe the expected behavior step by step.
* Do NOT include Python code, function definitions, or import statements in your prompt.

* 입출력 형식을 구체적으로 작성하세요.
* 사용해야 할 Python 내장 함수를 언급하세요 (예: `input()`, `print()`).
* 예상되는 동작을 단계별로 설명하세요.
* 프롬프트에 Python 코드, 함수 정의, import 문을 포함하지 마세요.

__Happy prompting!__

## Grading Criteria

| Criteria | Points |
|:--------:|:------:|
| Does the prompt avoid containing Python code? | 2 |
| Does the generated code pass the tests? | 3 |

``From here is common to all assignments.``

## Submission

1. Modify the contents of the `prompt.txt` file to write your prompt.
2. Use the GitHub online editor to commit and push your changes. (See below for detailed instructions)
3. At the Actions tab of your Github repository, please check the result.

## How to Use the GitHub Online Editor

* Press the <kbd>.</kbd> key while viewing the files in your repository on GitHub. This will launch a web version of VS Code.
* Make your changes to the `prompt.txt` file.
* To commit your changes, click on the branch icon on the left sidebar (the third icon after the magnifying glass).
* Click the "+" sign next to the filename to stage your changes.
* Write a brief description of your changes in the text box above.
* Click "Commit & Push."
* Click "Back to Repository" on the branch icon to return to your repository.

## Writing Descriptive Git Commit Messages

* To help you develop a better coding habits, we encourage descriptive Git commit messages when committing changes to your repositroy.
* A good commit message clearly explains what you changed and why, making it easier for you to understand your work later.

### Guidelines for Commit Messages
* Describe the change more specifically, e.g., "Describe program to print greeting" or "Improve prompt with input/output details".
* Use Action Verbs: Start with words like "Add", "Fix", "Update", or "Refactor".

* Avoid Vague Messages: Messages like "update" or "fix" can be too general.

* Keep It Concise: Aim for 15-50 characters, but ensure clarity.
* Examples:
  * Good: "Add detailed prompt for greeting program"
  * Bad: "update", "fix 1", "changed file"

### Why It Matters
* Clear commit messages improve collaboration, debugging, and code review in real-world projects.

### Resources
* [How to Write a Git Commit Message](https://cbea.ms/git-commit/)

## NOTICE REGARDING STUDENT SUBMISSIONS

* Your submissions for this assignment may be used for various educational purposes. These purposes may include developing and improving educational tools, research, creating test cases, and training datasets.

* The submissions will be anonymized and used solely for educational or research purposes. No personally identifiable information will be shared.

* If you do not wish to have your submission used for any of these purposes, please inform the instructor before the assignment deadline.

## Acknowledgments

* This assignment template is based on the framework registered as #C-2025-016393 in the Korea Copyright Commission.

``Until here is common to all assignments.``
