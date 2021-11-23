# Design patterns used
When going about this project we looked at many different design patterns that would best suit our requirements.As a group we felt that the two design patterns described below that best suited our project were Iterator and Strategy.

## Iterator 
The iterator involves several keys traits, iterator, container and concrete classes for each. The iterator pattern is a design pattern in which an iterator is used to traverse a container and access the container's elements. The reasons we chose the Iterator design pattern are:
1. We understood that the program would end up being complex and we wanted to hide that from the client.
2. Any containers that supports the Iterator object, can use the Iterator.
3. The Iterator Design pattern provided us with flexibility, easier implementation, testing and reuse of code.

### Benefits of using Iterator 
1. It is a solution to `ConcurrentModificationException`. The Iterator object can remove member object while traversing the collection.
2. Code becomes easier to understand and test. Clean Code is implemented because client does not use a complex interface.
3. Iterator incorporates the Single Responsibility and Open/Closed SOLID principles.
4. Allows for better system re usability.

### Disadvantages of using Iterator
1. Not the best for simple collections.It can be considered overkill for smaller applications but in our case since we can't say for certain how much data the user might place in the collection we implemented Iterator. 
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

