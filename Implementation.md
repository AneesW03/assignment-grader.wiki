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
4. Specific ZIP File Naming: "<studentID>+AnyString.zip" example: 816031212_A1.zip, 816031212Assignment1.zip
4. Specific Zip File Structure:
```
resources/assets
  <studentID_A1>.zip
  <studentID_A1>.zip
```
Each individual submission should be placed as a ZIP file under src/main/java/resources/assets and the ZIP files must not contain nested directories. Java files should be selected and compressed directly.

<img width="754" alt="image" src="https://github.com/user-attachments/assets/3d23806a-24aa-4a8a-a789-f6b90228782a">

The resulting ZIP file from this image is an example of a properly setup ZIP file and must be renamed before it can be placed in the directory as a student submission.


 