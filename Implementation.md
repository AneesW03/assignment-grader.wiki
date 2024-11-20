## How to Run:
### 1. Clone the Repository
* Open the terminal or command prompt and run:
```bash
git clone https://github.com/AneesW03/assignment-grader.git
```

### 2. Navigate to the local files
* In the terminal or command prompt run:
```bash
cd assignment-grader
```

### 3. Build the Project
* In the terminal or command prompt run:
```bash
mvn package
```

### 4. Insert Submissions
* In the terminal or command prompt run:
```bash
cd src/main/resources/assets
```
```bash
start .
```
* Drag ZIP submission into this opened directory.

### 5. Run the Application
* In the terminal or command prompt run:
```bash
cd ..\..\..\..
```
```bash
mvn exec:java -Dexec.mainClass="com.assignmentgrader.app.Main"
```

### 6. View Generated Report
* In the terminal or command prompt run:
```bash
cd target/unzipped
```
```bash
start .
```
* Navigate inside student submission and open the PDF report.

## Setup Requirements
1. Java Development Kit 17 or newer
2. Maven 3.8 or newer
3. Apache PDFBox (installed via Maven during building)
4. Specific Zip File Structure:
```
resources/assets
  <studentID_A1>.zip
  <studentID_A1>.zip
```
<iframe width="560" height="315" src="https://www.youtube.com/watch?v=EZVuE8BwoF8" frameborder="0" allowfullscreen></iframe>



 