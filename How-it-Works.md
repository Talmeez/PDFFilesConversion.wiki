This page provides a technical description of the project and explains the working of the project.

### Features
* Document(s) conversion to PDF
* Moving Document(s) to another Directory

### API Used
This application uses **GroupDocs.Conversion-cloud** and **GroupDocs.Storage-cloud** API SDK for .Net to convert documents to PDF and move them to another directory.

### Description of Code
* **Default.aspx**
is the web page under web project “PDFFilesConversion” which contains the functionality of file(s) conversion to PDF. It contains two list boxes and a convert button.

* **Conversion.cs**
is the Conversion file present under web project “PDFFilesConversion” folder “ConversionAPI” which contains implementation of converting the documents to PDF format by using **GroupDocs.Conversion-Cloud** API SDK and saving them to another folder "conversion" of GroupDocs Cloud storage.

* **Storage.cs**
is the Storage file exist under web project “PDFFilesConversion” folder “StorageAPI” which contains implementation of getting list of files information of a GroupDocs Cloud storage directory and moving the documents to another directory by using **GroupDocs.Storage-Cloud** API SDK.

* **Constants.cs**
is the Constants file present under web project “PDFFilesConversion” folder “Constant” which contains Constants information used in this project.