# Design patterns used
When going about this project we looked at many different design patterns that would best suit our requirements. As a group we felt that the two design patterns that best suited our project were Iterator and Strategy.

## Iterator 
The iterator involves several keys traits, iterator, container and concrete classes for each. The iterator pattern is a design pattern in which an iterator is used to traverse a container and access the container's elements. The reasons we chose the Iterator design pattern are:
1. We understood that we would need to read several types of files and the iterator pattern offered the necessary functionality to create an abstraction of these files.
3. The Iterator Design pattern provided us with flexibility, easier implementation, testing and reuse of code.

### Benefits of using Iterator 
1. It is a solution to `ConcurrentModificationException`. The Iterator object can remove member objects while traversing the collection.
2. Code becomes easier to understand and test. Clean Code is implemented because client does not use a complex interface.
3. Iterator incorporates the Single Responsibility and Open/Closed SOLID principles.
4. Allows for better system re-usability.

### Disadvantages of using Iterator
1. Not the best for simple collections. It can be considered overkill for smaller applications but in our case since we can't say for certain how much data the user might place in the collection we implemented Iterator.

2.Uses more memory than direct element access. 

### All uses of Iterator in project 

The code below is the Iterator interface for the project. This interface contains two methods hasNext(); and File next();
```
package com.groupassignment;

import java.io.File;

public interface FileIterator {
    public Boolean hasNext();
    public File next();
}
```


The code below is the container class, this uses constructor of type FileIterator. 
```
package com.groupassignment;

public interface IContainer {
    public FileIterator createIterator();
}
```
The code below is for two classes in the iterator design pattern. This is RenameFiles and FilesIterators (Don't be confuse from the interface FileIterator). The RenameFiles implements IContainer while FilesIterators implements FileIterator.
```
package com.groupassignment;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.zip.ZipInputStream;
import java.util.zip.ZipEntry;

public class RenameFiles implements IContainer {
    private ArrayList<File> files = getFilesFromFolder();
    private int index;

    public FilesIterator createIterator() {
        FilesIterator files = new FilesIterator();
        return files;
    }

    private class FilesIterator implements FileIterator {
        @Override
        public Boolean hasNext() {
            if (index < files.size()) {
                return true;
            } else {
                return false;
            }
        }

        @Override
        public File next() {
            return files.get(index++);
        }
    }

    private ArrayList<File> getFilesFromFolder() {
        File folder = new File("filesToRename");
        ArrayList<File> pdfFiles = new ArrayList<File>();

        File[] files = folder.listFiles();

        for (File file : files) {
            if (file.getName().contains(".zip")) {
                unzipFile(file);
            }

        }

        files = folder.listFiles();
        for (File file : files) {
            if (file.getName().contains(".pdf")) {
                pdfFiles.add(file);
            }
        }
        return pdfFiles;
    }

    private void unzipFile(File file) {
        try {
            FileInputStream fis = new FileInputStream(file);
            ZipInputStream zis = new ZipInputStream(fis);
            ZipEntry ze = zis.getNextEntry();
            while (ze != null) {
                String fileName = ze.getName();
                File newFile = new File("filesToRename/" + fileName);
                newFile.createNewFile();
                FileOutputStream fos = new FileOutputStream(newFile);
                int len;
                byte[] buffer = new byte[1024];
                while ((len = zis.read(buffer)) > 0) {
                    fos.write(buffer, 0, len);
                }
                fos.close();
                ze = zis.getNextEntry();
            }
            zis.closeEntry();
            zis.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```
## Strategy 
Strategy pattern, allows its algorithms to be changed at run time. The traits of the Strategy Design pattern are the interface, algorithms that implement that interface and context. The reasons we chose the Strategy Design for the project. 
1. We needed to use several algorithms with variations.(example Convention2RenameStrategy,NoConventionRenameStragtegy and Convention1to2Strategy). These 3 classes have related behaviors. We needed to use a concrete class to implement the algorithm.
2.There are conditional statements around several related algorithms.

### Benefits of using Strategy
1. Clean code because you separate the classes instead of having one big class. 
2. Easy to switch between different algorithms in runtime.

### Disadvantages of using Strategy
1. In order to select the right strategy for the situation the application needs to be aware of the strategies. 
2. In most cases, the application configures the Context with the required Strategy object. Therefore, the application needs to create and maintain two objects in place of one.


### All uses of Iterator in project 

The code below IChangeName class is the interface. This contains the methods changePDFName and FindStudent which are implemented by the 3 algorithms Convention2RenameStrategy,NoConventionRenameStragtegy and Convention1to2Strategy.

```
package com.groupassignment;

public interface IChangeName{
    public Student changePdfName();
    public Student findStudent(String fullname);
}
```
This code below, Convention1to2Strategy implements the interface above. This class is one of 3 that can be used by the concrete class to implement the algorithm.
```
**public class Convention1To2Strategy implements IChangeName{**
    **private File oldFilename;**
    **private List<Student> list;**

    public Convention1To2Strategy(File file, List<Student> students) {
        this.oldFilename = file;
        this.list = students;
    }

    @Override
    public Student changePdfName(){
        Student student;
        Path toBeRenamedPath = Paths.get(oldFilename.getPath());
        String newFilename;
        Scanner scan;
        String fileName = oldFilename.getName();
        try {
            scan = new Scanner(fileName);
        } catch (Exception e) {
            System.out.println("File not found");
            return null;
        }
        scan.useDelimiter("_");
        //read myElearning code
        scan.next();
        //read first and last names
        
        String originalName = "";

        while(scan.hasNext()){
            originalName = scan.next();
        }

        student = findStudent(fileName.replaceAll("\\s", "").toLowerCase());

        if(student != null){
            newFilename = student.getFullName()+"_"+ student.getIdentifier()+"_"+"assignsubmission_file_"+ originalName;
            scan.close();
            try{
                File renamedFiles =new File("filesToRename/renamedFiles/");
                if(!renamedFiles.exists()){
                    renamedFiles.mkdir();
                }
                Files.copy(toBeRenamedPath, (new File("filesToRename/renamedFiles/" + newFilename).toPath()), StandardCopyOption.REPLACE_EXISTING);
                return student;
            }
            catch(Exception e){
                e.printStackTrace();    
            }
        }
        scan.close();  
        return null; 
    }

    public Student findStudent(String fileName) {
        if(fileName == null){
            return null;
        }
        for(Student s: list){
            if(fileName.contains(s.getIdentifier().replaceAll("\\s", "").toLowerCase())){
                return s;
            }
        }
        return null;
    }
}
```
```
package com.groupassignment;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.util.List;
import java.util.Scanner;

public class Convention2RenameStrategy implements IChangeName {
    private File oldFilename;
    private List<Student> list;

    public Convention2RenameStrategy(File file, List<Student> students) {
        this.oldFilename = file;
        this.list = students;
    }

    @Override
    public Student changePdfName(){
        Student student;
        Path toBeRenamedPath = Paths.get(oldFilename.getPath());
        String name;
        String fullname;
        String newFilename;
        String originalName = "";
        Scanner scan;
        
        try {
            scan = new Scanner(oldFilename.getName());
        } catch (Exception e) {
            System.out.println("File not found");
            return null;
        }
        scan.useDelimiter("_");
        name = scan.next();
        //read identifier
        scan.next();

        //read assignSubmissionFile
        scan.next();
        scan.next();
        fullname = name;

        while(scan.hasNext()){
            originalName += scan.next();
        }
        

        student = findStudent(fullname);
        if(student != null){
            newFilename = student.getFullName()+"_"+ student.getIdentifier()+"_"+"assignsubmission_file"+"_"+ originalName;
            scan.close();
            try{
                File renamedFiles =new File("filesToRename/renamedFiles/");
                if(!renamedFiles.exists()){
                    renamedFiles.mkdir();
                }
                Files.copy(toBeRenamedPath, (new File("filesToRename/renamedFiles/" + newFilename).toPath()), StandardCopyOption.REPLACE_EXISTING);
                return student;
            }
            catch(Exception e){
                e.printStackTrace();    
            }
        }
        scan.close();  
        return null; 
    }

    public Student findStudent(String fullname) {
        if(fullname == null){
            return null;
        }
        for(Student s: list){
            if(s.getFullName().replaceAll("\\s", "").toLowerCase().equals(fullname.replaceAll("\\s", "").toLowerCase())){
                return s;
            }
        }
        return null;
    }
}
```
```
package com.groupassignment;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.util.List;

public class NoConventionRenameStrategy implements IChangeName{
    private File oldFilename;
    private List<Student> list;

    public NoConventionRenameStrategy(File file, List<Student> students){
        this.oldFilename = file;
        this.list = students;
    }

    public Student changePdfName() {
        Student student;
        Path toBeRenamedPath = Paths.get(oldFilename.getPath());
        String newFilename;
        String fileName = oldFilename.getName();

        student = findStudent(fileName.toLowerCase().replaceAll("\\s", ""));

        if (student != null) {
            newFilename = student.getFullName() + "_" + student.getIdentifier() + "_" + "assignsubmission_file" + "_"
                    + fileName;
            try {
                File renamedFiles =new File("filesToRename/renamedFiles/");
                if(!renamedFiles.exists()){
                    renamedFiles.mkdir();
                }
                Files.copy(toBeRenamedPath, (new File("filesToRename/renamedFiles/" + newFilename).toPath()), StandardCopyOption.REPLACE_EXISTING);
                return student;
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
        return null;
    }

    public Student findStudent(String fileName) {
        if(fileName == null){
            return null;
        }
        for (Student s : list) {
            if (fileName.contains(s.getIdNumber())) {
                return s;
            }
        }

        for (Student s : list) {
            if (fileName.replaceAll("\\s", "").toLowerCase().contains(s.getFullName().toLowerCase().replaceAll("\\s", ""))) {
                return s;
            }
        }
        return null;
    }
}
```

```
package com.groupassignment;

public class RenameContext{
    private IChangeName strategy;

    public RenameContext(IChangeName strategy) {
        this.strategy = strategy;
    }

    public Student changePdfName() {
        return strategy.changePdfName();
    }
}
```

# Conformance to SOLID
1. The Single-responsibility principle: The implementation of the Iterator design pattern helped ensured that this principle was maintained.Every Class in the program has a single responsibility. 


 
2. The Open–closed principle:The design pattern Strategy helps maintain this principle. By adding a new strategy class that implements the strategy interface it allows for extension with out modification. Example, if we want to add a new convention to the program we can do this by simply having a class implement the strategy interface. 
```

public class NewConvention implements IChangeName{
    private File oldFilename;
    private List<Student> list;

    public NewConventionStrategy(File file, List<Student> students){
        this.oldFilename = file;
        this.list = students;
    }
```

 
3. The Liskov substitution principle: In the renameContext class, we use the IChangeName interface to interchangeably refer to any of the strategies that implement it. This behaviour conforms to the Liskov Substitution principle.

```
package com.groupassignment;

public class RenameContext{
    private IChangeName strategy;

    public RenameContext(IChangeName strategy) {
        this.strategy = strategy;
    }

    public Student changePdfName() {
        return strategy.changePdfName();
    }
}

```
```
 if(data.length >= 2 && data[0].contains(" ") && data[1].length() == 6){
                renameContext = new RenameContext(new Convention2RenameStrategy(file, students));
                result = renameContext.changePdfName();
```
```
 if(randomCodes[0].length() == 10 && randomCodes[1].length() == 6){
                    renameContext = new RenameContext(new Convention1To2Strategy(file, students));
                    result = renameContext.changePdfName();
```

4. The Interface segregation principle: All classes use the interface methods that they need. No classes contain any unnecessary methods.
> Take a look at : 
* Convention1To2Strategy.java
* Convention2RenameStrategy.java 
* NoConventionRenameStrategy.java 

```
public class Convention1To2Strategy implements IChangeName{
    private File oldFilename;
    private List<Student> list;

    public Convention1To2Strategy(File file, List<Student> students) {
        this.oldFilename = file;
        this.list = students;
    }

    @Override
    public Student changePdfName(){....}
```

They all utilize the method from the interface they are implementing from. 


5. The Dependency inversion principle: Open-Close principle and Liskov substitution is maintained in the program hence the dependency inversion principle. 



# Class Diagram 
<img src="https://i.ibb.co/8DfyryT/Untitled-Diagram-12-2-drawio.png" alt="Untitled-Diagram-12-2-drawio" border="0">