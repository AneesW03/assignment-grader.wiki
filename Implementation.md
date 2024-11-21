## How to Run:
### 1. Clone the Repository
* Clone through Visual Studio Code's Source Control options or open the terminal or command prompt and run and open in Visual Studio Code or supported IDE:
```bash
git clone https://github.com/AneesW03/assignment-grader.git
```
![image](https://github.com/user-attachments/assets/c1556c6b-31fb-40d4-91ec-150a24ed2787)


### 2. Build the Project
* In Visual Studio Code open a new terminal and run `mvn package`

### 3. Insert Submissions
Navigate to the `src\main\resources\assets`. Right click and select "Reveal in File Explorer" and then add ZIP submissions.

### 4. Run the Application
Navigate to the directory `src\main\java\com\assignmentgrader\app`. Right click and select "Run Java" on the `Main.java` file
<img width="472" alt="image" src="https://github.com/user-attachments/assets/7620d7da-9bfa-4538-8ffc-98eb9aff35b9">

### 5. View Generated Report
* Navigate to the directory `target\unzipped` and open the directory that contains the PDF report. Right click and select "Reveal in File Explorer" on the PDF file and open with desired viewer.
<img width="539" alt="image" src="https://github.com/user-attachments/assets/7ad9ca52-3680-475b-b8dc-a520ddba5aad">


## Setup Requirements
1. Java Development Kit 17 or newer
2. Visual Studio Code IDE
2. Maven 3.8 or newer
3. Apache PDFBox (installed via Maven during building)
4. Specific ZIP File Naming: "<studentID>+AnyString.zip" example: 816031212_A1.zip, 816031212Assignment1.zip
4. Specific Zip File Structure:
```
resources/assets
  <studentID_A1>.zip
  <studentID_A1>.zip
```
Each individual submission should be placed as a ZIP file under src/main/resources/assets and the ZIP files must not contain nested directories. Java files should be selected and compressed directly.

<img width="754" alt="image" src="https://github.com/user-attachments/assets/3d23806a-24aa-4a8a-a789-f6b90228782a">

The resulting ZIP file from this image is an example of a properly setup ZIP file and must be renamed before it can be placed in the directory as a student submission.


 