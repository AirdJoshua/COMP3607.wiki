/** responsible for changing the names of submitted files from naming convention 1 to naming convention 2
* is one of the implementations of the strategy design pattern*/
# class Convention1To2Strategy implements IChangeName{
	
	public Convention1To2Strategy(File file, List<Student> students){
	}

/** returns a Student object containing the data of the student that submitted the pdf, renames the pdf file to convention 2 and moves it to a new folder */
	public Student changePdfName(){
	}

/** returns a Student object that reflects the name of the student that submitted a pdf file
* takes in the name of the submitted pdf as a parameter, that is used to search for the student */
	public Student findStudent(String fileName){
	}

}


/** responsible for taking the names of submitted files that may be in convention 2, and  converting them to convention 2, as some files may not be fully in line with convention 2*/
class Convention2RenameStrategy implements IChangeName{

# public Convention2RenameStrategy (File file, List<Student> students){
}
	
/** returns a Student object containing the data of the student that submitted the pdf, renames the file to convention 2 and moves it to a new folder*/
	public Student changePdfName(){
	}

/** returns a Student object that reflects the name of the student that submitted a pdf file
* takes in the name of the student who submitted the pdf as a parameter, and this name is used to search for the student */
	public Student findStudent(String fullname){
	}

}


/** contains the main running class that interacts with all other classes of the system to perform the required task of changing the names of pdf files
* creates a list of Student objects based on a csv file containing Student data, uses an Iterator to cycle through the student submission files, determine which convention they are in and use one of the strategies to rename the files and move them to a different folder 
* determines which students did not submit the pdf and writes their information to a file*/
class FileFixer{
}


/** custom interface for cycling through lists of files 
* utilized in the FileFixer class
* implemented by the private FilesIterator class*/
interface FileIterator{
} 


/** provides the algorithm that should be implemented by the implementations of the strategy class
* implemented by the Convention1To2Strategy, Convention2RenameStrategy and the NoConventionRenameStrategy */
interface IChangeName{	
} 


/** mandatory container interface for implementation of the Iterator strategy
* implemented by the RenameFiles class */
interface IContainer{
}


/** responsible for taking the names of files that do not conform to any convention, renaming them to convention 2, and then moving the files to a new folder*/
# class NoConventionRenameStrategy{

	public NoConventionRenameStrategy(File file, List<Student> students){
}

/** returns a Student object containing the data of the student that submitted the pdf, renames the pdf file to convention 2 and moves it to a new folder */
	public Student changePdfName(){
	}

/** returns a Student object that reflects the name of the student that submitted a pdf file
* takes in the name of the submitted pdf as a parameter, that is used to search for the student */
	public Student findStudent(String fileName){
	}

}


/** provides the context in the strategy design pattern, stores which strategy would be used for a file that needs to be renamed*/
class RenameContext{
	
	public RenameContext(IChangeName strategy){
}

/** returns a Student object after it applies a strategy to a file */
public Student changePdfName(){
}

}


/** responsible for the manipulation of files such as unzipping, iterating and retrieving files from a folder */
# class RenameFiles implements IContainer{

	/** returns a FilesIterator object after creating a new FilesIterator */
	public FilesIterator createIterator(){
}
	/** private class only accessible by the RenameFiles class
* implements the FileIterator interface */
# private class FilesIterator implements FileIterator{

/** returns a Boolean value depending on whether the collection of files being iterated has another file */
	public Boolean hasNext(){
}

/** retrieves the next object from the collection of files and returns the File object*/
public File next(){
}

}

/** retrieves all the files from a designated folder, unzips each file, and adds it the ArrayList of files that is returned*/
private ArrayList<File> getFilesFromFolder(){
}

	/** unzips the file that is passed in as a parameter to the function
* has no return value*/
	private void unzipFile(File file){
}

}

/** responsible for storing information about a student, as well as retrieving information about a student using various getters */
class Student{

public Student(String identifier, String fullName, String idNumber, String emailAddress, String status, String grade, String maxGrade, String canChangeGrade, String lastChanged, String feedback) {
}

public Student(String identifier, String fullName, String idNumber, String emailAddress, String status, String grade, String maxGrade, String canChangeGrade, String lastChanged) {
}

	public String getIdentifier(){
}

public String getFullName(){
}

public String getIdNumber() {
}

public String getEmailAddress(){
}

public String getStatus(){
}

public String getGrade(){
}

public String getMaxGrade(){
}

public String getCanChangeGrade(){
}

public String getLastChanged(){
}

public String getFeedback(){
}

/** reads Strudent data from a csv file, creates a Student for each set of data, and returns an ArrayList of Students
* accepts a String parameter that contains the file path of the csv File*/
public static ArrayList<Student> getStudents(String csvFilePath){
}

	public String toString(){
}

}

