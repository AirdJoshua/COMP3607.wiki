# Major Requirements 
<img src="https://i.ibb.co/7QxxX9k/major.jpg" alt="major" border="0">
<a href="https://imgbb.com/"><img src="https://i.ibb.co/2WPzd8K/require.jpg" alt="require" border="0"></a>




# Use Cases
###  Use Case 1: 
Actor(s):Lecturer

A student presents the lecturer with a drive that contains the assignment submissions for his group as they were unable to access myElearning to upload the project there. As a result of this, the files submitted by the student do not follow a naming convention. The lecturer would like to get these files in the myElearning system so they use the FileFixer application. The lecturer places the zip file containing the files in the filesToRename folder of the FileFixer application. She also places a CSV file containing the relevant information named studentData.csv into the studentDataSheet folder. After running FileFixer, she gets the files renamed to the convention that is accepted by myElearning, or no students were found and therefore no files are renamed.

### Use Case 2: 
Actor(s):Lecturer

A lecturer receives an email from a student explaining that they did not submit their assignment and attached to that email is an assignment document. Before responding to the email, the lecturer decides to check whether the student originally sent their assignment document. The lecturer opens FileFixer and adds all of the originally submitted files to the filesToRename folder. He adds the studentData.csv file containing the student data for the entire class to the studentDataSheet folder. After running fileFixer, he sees that the student’s submission is indeed missing from the original submissions. If the student does not show in the missing submissions folder, his submission was among the original submissions. The lecturer responds to the student accordingly.

### Use Case 3:
Actor(s):Lecturer

 A lecturer checks the submission box of his assignment after the due date as he would like to mark these assignments. He downloads all of the files in a zipped folder and places the zipped folder in the filesToRename folder. He then retrieves a csv file that contains all the student information for that relevant course and places it in the studentDataSheet folder. However unbeknownst to him, he has selected the wrong file. He then runs FileFixer, but as a result of the wrong csv file being used, the program outputs a file that says that all of the students’ submissions are missing.

Outcome: A file indicating that every student in the class has not submitted their assignment.

# Target User
The Target User for the program are UWI Lecturers using the Myelearning platform. 
