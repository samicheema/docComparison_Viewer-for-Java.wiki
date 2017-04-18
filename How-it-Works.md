This document provides a technical description of the project and explains the working of the project.

**Features**

In this application a user can

* Compare documents
* View compared document
* Download compared document


**APIs Used**

This application used GroupDocs.Comparison API for Java v16.11.0 to compare two documents and GroupDocs.Viewer API for Java v3.7.0 to view the compared document

**Description of Code:**

#### Index.jsp #### 
Is the file present under “WEB-INF” folder in “src/main/webapp” folder which contains the html. It gets two documents compare them and shows the compared document.

#### FileUploadController.java #### 
Is the controller file present under “Controllers” folder “src/main/java/com/docs/controller” which contains code implementation of uploading two documents, verification of their extensions and make them ready for comparison.

#### ComparisonGenerator.java #### 
Is the class present under “src/main/java/com/docs/comparison” folder which contains the code implementation of comparing two documents using GroupDocs.Comparison API.

#### ViewGenerator.java #### 
Is the class present under “src/main/java/com/docs/viewer” folder which contains the code implementation of converting compared document into image using GroupDocs.Viewer API.
