#Architecture of our project:

Welcome to the architecture page of the **scientific article** project.

##Document scope:
This document contains the overview of the architecture of the **scientific article** example project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

##Process topology:

The following diagram lays out the process topology of the project:

![Topology](https://github.com/CyberDani/scientific-article-ubbse2016/blob/media/pic1_2.png)

##Processes:
The project consists of the following processes:

1. **Database** - a MongoDB database will run on a server.
1. **Desktop Client** - compact client running on Java desktop application on a PC, sending and receiving data from the server.

##Communication between processes:
The processes communicate with eachother by the following:
* the database is sending and recieving data from the client;
* the desktop PC client communicate with the database managed by the jdbc driver;

##Components
The following diagram presents the main components per process:

![UML representation](https://github.com/CyberDani/scientific-article-ubbse2016/blob/media/pic1_3.png)

The components' descriptions:
* **PDFProcessor** - Provides information about the text:
   + Average font size;
   + Title font size;
   + Titles;
   + Average row number/paragraph.
* **GUI**
   + You can load a PDF;
   + After processing the GUI shows if a PDF is scientific or not;
   + You can run a Crawler to gather PDF's;
   + You can save these data;
   + You can load statistics about processed PDF's.
* **MongoDBjdbc**
   + Create connection between mongoDB database and the desktop client application;
   + This component contains functions which can manipulate datas.
* **Weka**
   + This component collects the PDF information from the database;
   + Builds the training set from it;
   + Uses machine learning algorithms in order to predict an unseen PDF.
* **Crawler**
   + It can dowload PDF's from a given URL;
   + It can extract metadata from a page.
* **PDFData**
   + Is the representation of the PDF (model component).

##Significant decisions
1. Use Java for the desktop client application.
1. Use MongoDB as database.
1. Desktop client uses JavaFX for GUI.
1. Desktop client uses PDFBox library to process the PDF`s content.
1. Desktop client uses weka library in order to work with artifficial intelligence.
1. Desktop client uses crawler(Apache Nutch) library in order to get the metadata of the PDF from the webpage and to download all the PDFs from a specific URL.
1. Use git as version control system.
1. Host code open-source on gitHub.
1. Use Waffleio for tracking the project management.