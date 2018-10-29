This page provides a technical description of the project and explains the working of the project.

### Features
* Document(s) conversion to PDF

### API Used
This application used GroupDocs.Conversion-cloud API SDK for .Net to convert documents to PDF format

### Description of Code
* **Default.aspx**
Is the web page for file present under “WEB-INF” folder in “src/main/webapp” folder which contains the html. It gets two documents compare them and shows the compared document.

* **Conversion.cs**
Is the controller file present under “Controllers” folder “src/main/java/com/docs/controller” which contains code implementation of uploading two documents, verification of their extensions and make them ready for comparison.

* **Storage.cs**
Is the class present under “src/main/java/com/docs/comparison” folder which contains the code implementation of comparing two documents using GroupDocs.Comparison API.

* **Constants.cs**
Is the class present under “src/main/java/com/docs/viewer” folder which contains the code implementation of converting compared document into image using GroupDocs.Viewer API.