#Design of our project:

Welcome to the design page of the **scientific article** project.

##Scope of the document:

The document is about the design of the **Scientific Article** project. This document is made to help the development, find coding problems, but is also an assignment of the Software Engineering university subject.

##Used design patterns:

**Abstract DAO factory pattern** - The data access and manipulation is realized by a JdbcDAOFactory class. It has a single method which returns a JdbcPdfDAO.

**Singleton pattern** - The ConnectionManager class is a singleton class, because it has only one instance from which we get the instance.

**Proxy pattern** - Meanwhile the data is processed(training set is building up or it is learning), the screen on the FXML GUI is locked and a waiting message is shown on it.

##Class-level structure

 * Selected components: **MongoDBJdbc**, **GUI**, **PDFData**
 * Relevant classes: 1. **MongoDBJdbc** - PDFDAO - It is responsible for the database procedures.
                  1. DAOFactory

##Load PDF scenario

Load PDF and process it. By pressing the load PDF button it will process the PDF: 
 * First the PDF get's processed by a processor class.
 * The processed data is shown on GUI.
 * Referred user story numbers: 2, 3, 4, 6, 9, 10, 14, 21, 28;

![sequence diagram](https://github.com/CyberDani/scientific-article-ubbse2016/blob/media/sequenceDiag.png)