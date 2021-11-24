# Objectives
The system will accept a PDF file named according to convention 1, as well as an excel
document that will contain the information of the students in the class. It will then parse
the name of the PDF file, match that file to a student in the provided CSV file if they
exist and rename the file according to convention 2 using the information stored in the
CSV file. This process will be repeated for each PDF file in the folder. While doing this,
the system will keep track of any missing, or duplicated submissions found.


## Assumptions
* The system will not parse a file that does not have the name or ID of a student
* The CSV file will contain the information necessary for the program to generate a
filename that follows convention 2.
* The system will not assume any file that appears to be in convention 2 contains correct information so it will reconstruct the file with the data in the csv.
* Renamed files will be placed in the renamedFiles folder any missing submissions will be noted in the missingStudents.txt file
* We assume that any pdf with a name/id that does not exist in the csv will be counted as invalid.
















# Success Criteria
The success of this project will be measured by these three points;
* All PDFs that conform to convention 1 will be convert to convention 2 and be accepted by myelearning. 
*  We must successfully evaluate the system's performance with adequate test
cases.
*  The finished code developed should follow all SOLID design principles and have
 two design patterns.
* Complete the all sample cases miss provided. 



# Constraints/Risks
A time constraint will be dealt with during the development of this system. As this project
must be developed before the 17th of November, careful planning and time management
must be utilized if the implementation is to be finished by the deadline. Additionally, the
project milestones are unclear as requirements may change over the development
process, or initial estimates may be too conservative or ambitious. To combat this, the
agile development method will be used to minimize these risks as it allows for a flexible
schedule and adaptive planning of milestones.
