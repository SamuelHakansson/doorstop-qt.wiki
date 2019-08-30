* When opening the application, you are forced to select the working directory. This working directory should contain three doorstop folders. These folders has to contain the name of the data you are working with, currently this is **Requirements**, **Tests**, and **Products**. If you want to start from scratch, create three empty folders with valid names.

* The application consists of three views arranged from top to bottom, these are named Requirements, Tests, and Products. Each of these views has a workflow from left to right.

* The leftmost pane is a view of documents, each entry is a document.

* The pane to the right of the view of documents is a view of items. Each document consists of items. 

* In both of these views (documents and items), you can create (a sibling or a child), remove, and reorder the content. They also keep in memory the changes you made in these views, so that you can revert them by clicking the revert button to the right in the bottom of the view.

* There can only be one root document for each Doorstop database.

* Each item gets a _uid_ when it is created. The _uid_ starts with the name of the document and ends with three numbers, the first item gets 001.

* In the search box on the top left you can search for item uid's or its title. The title of an item is whatever comes after four asterisks and ends with \n in the text. Another way of describing it is what comes after the first bold text. If no bold is used in the document will only display its uid.

* Regarding the attributes **Active**, **Dervied**, **Normative** and **Heading**, check the doorstop documentation at https://doorstop.readthedocs.io/en/latest/reference/item/#standard-attributes.

* The third view of four contains a **Description** field and some specific fields for the view.

  * For **Requirements**, these extra fields are **Decision Log** and **Decision takers**.
  * For **Tests** and **Products**, these are **Input variables** and **Expected results**.

* Fields:
  * **Description**: a markdown text field. Pictures can be added by drag and drop while in edit mode. If not in edit mode, the url to the picture will be added but it will not be displayed. This field is named "text" in the doorstop item .yml file.
  
  * **Decision log**: a simple text field.
  
  * **Decision takers**: a column of text entries.
  
  * **Input variables**: two columns of text entries. The left being the name variable and the right being the value. Input variables are used to alter the Description of tests when "Publish linked test for product" is used.
    
    * **Input variables in Tests**: The variables entered in this field are the default variables for all the products that will link to it. When a product item is linked to a test item, it will fetch the variables and add it to the product item. When a variable is added to a test item, that variable will be added to all linked product items.
    
    * **Input variables in Products**: All occurences of the Name of the variable in the description of the test items will be changed to the Value of the variable. The test items here are the ones linked to the product item.
  
  * **Expected results**: a markdown text field just as Descripton.
    
    * **Expected results in Tests**: Here, the idea is the same as for Input variables in Tests, i.e. it's used as a default for the product items. When a test and product is linked, the **Expected results** for that test will be available in the "Expected results" of the product item when clicking on the name (uid) of the test item in the **Link test** view.
    
    * **Expected results in Products**: The text here will be added at the end of the text of the test item it is linked to in the published .html when **Publish linked test for product** is used.

* When clicking (or in some cases double-clicking) a field or clicking the **Edit** button, you start get into edit mode for the item. When you type in new information into any of the fields, you will be able to click the **Preview** button, **Save** button or **Revert** button. The changes are made are saved in cache, which means that if you go to another item and then go back, you will be able to start where you left off.

* To the right you will find the linking view, in this view, you are able to link items to other items both within its own doorstop database and to the other two databases.

    * The top linking view refers to linking within its own database, here you add a **parent link**, so it matters in which item you are when linking. These links will appear below the text in the published document.
    
    * The two link views below link items between the databases.

* **Publish**
    
  * **Publish locally**: Clicking publish locally will publish all documents in the view of the button. These .html documents will be stored in the folder of the doorstop data in the folder **/publish**.
  
  * **Publish linked test for product**: This button will take all the **linked tests** of the selected **product** item, exchange all the **Input variable** Names of the product item to the Value. After the text of the **Test** it will add the text of **Expected results of [item _uid_]**. These tests will be stored under the test folder with the name: tests-for-[uid of product item].
    
* On the top left you can choose to **Show/Hide views**. These settings are then stored so that the next time you open the program, you will open the same views.

* Clicking on **Store view** on the top left will store the positions of all the "splitters" i.e. it will store the width and height of all the movable rectangles in the application. This is stored using QSettings and the location is HKEY in Windows.

* The button **Select working folder** will open a dialog where you select a folder containing three folders, just as when the application is initialized. 

* The appearance of the application can be changed by the **Change theme** button. Choose between **Dark theme** (black and orange) and **White theme**.

* The three paths to the doorstop files are stored in a .json file next to where the application is executed.

* The selection of hiding a view creates a .json file next to where the application is executed. This file will tell the program which views to hide and which to show.

