## Table of Contents
* File Structure
* File Descriptions

```
sdnap/
├── index.php
├── css/
│   └── custom.css
|   └── myCSS.css
├── images/
│   └── SDSCLogo.jpeg
|   └── favicon.ico
├── DataTables/
│   
├── js/
│   └── functions.js
|   └── test.js
└── myPHP/
    └── addColumn.php
    └── addFileToDatabase.php
    └── dp.php
    └── deleteData.php
    └── donwload.php
    └── editColumn.php
    └── getFiles.php
    └── moveColumn.php
    └── postData.php
    └── removeColumn.php
    └── removeFiles.php
    └── updataData.php
    └── uploadFile.php
    └── uploadFile.php






```

### File Descriptions
* **index.php** - main page that displays the table and buttons along with the data. 
* **css/custom.css** - contains styling for the buttons
* **css/myCSS.css** - contains styling for drag and drop file upload
* **js/functions.js** - contains main functionality for the web app. (i.e function for buttons, drag and drop, table highlighting)
* **js/test.js** - sets up the main page for drag and drop, also determines how many rows are displayed.
* **myPHP/addColumn.php** - sends new column to the mySQL database 
* **myPHP/addFileToDatabase.php** -adds the file name to the database
* **myPHP/dp.php** - connect to the database, ****should be only change when developing local****.
* **myPHP/deleteData.php** - deletes a column or row from the table and database.
* **myPHP/download.php** - allows user to download the files
* **myPHP/editColumn.php** - allows edits to the columns of the database and table
* **myPHP/getFiles.php** - retrieves the files from the database to display on the table
* **myPHP/moveData.php** - allows column of the table and database to be swapped or moved.
* **myPHP/postData.php** - sends data (a table row entry) to the database
* **myPHP/removeColunm.php** - deletes a column from the table and database
* **myPHP/removeFile.php** - removes file from the server and database
* **myPHP/updateData.php** - update existing entry of the table and database
* **myPHP/uploadFile.php** - uploads file to server
