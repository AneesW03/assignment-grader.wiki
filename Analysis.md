## Major Requirements
* Accepts zipped files as submissions.
* Dynamically compiles and loads code.
* Tests compliance with predefined criteria.
* Handles invalid submissions and edge cases.


***

## Use Cases
### 1. Evaluating Valid Submissions
* **Input**: Valid ZIP file with **all** necessary Java files present (ChatBot.java, ChatBotPlatform.java, ChatBotGenerator.java, ChatBotSimulation.java)
* **Output**: PDF report with student information, total score and individual test results.

### 2. Evaluating Partially Correct Submissions
* **Assumptions**: It is assumed that the solution still compiles.
* **Input**: Valid ZIP file with **some** necessary Java files present.
* **Output**: PDF report with student information, total score and individual test results.

### 3. Evaluating Incorrect Submissions
* **Assumption**: It is assumed that the solution does not compile.
* **Input**: Empty ZIP file / ZIP file with some necessary Java files present / Incorrectly zipped ZIP file.
* **Output**: PDF report with student information, total score and does not compile test result.


***

## Target Students:
This tool is designed for educators who need automated grading tools for Java programming assignment submissions from Object Oriented 1 Programming at UWI St Augustine.
