* Three views; requirements, tests, and products.
* Search for items (both names and UID as queries) and clear the search box.
* Create, rename, remove, and reorder documents.
* Create and remove items.
* “Decision log” text field and “Decision takers” list as extra fields for requirements.
* Link within its own database (works natively in doorstop) as well as to the other two databases.
* Double click on a linked item (from another view) to load it (or right-click and press go to).
* Changes stored in cache if item is changed while in edit mode.
* Changes in the treeview of items are stored in a stack, i.e. moving, deletion, and creation of items.
* Add external references to an item.
* Review the links within its own database.
* Publish the collection of documents from each view/database.
* Publish test for a product. This takes all the linked tests for the product, exchanges the input variables (words) in the text, matches it to variables and exchanges it to the selected value. It also takes the expected results for the test (specifically for that product) and sets it last in the text for the item.
* Show/hide each view.
* The working folders and the showing/hiding is stored in a text file next to the .exe so that one only must initialize once. Changes made during runtime are stored as well.
* The button "Store view" stores the current window setup of the program.
* Change theme, choose between dark orange and white & black.
* Markdown rendering in the description and expected results view.
* Drag and drop pictures to these markdown views.
* Time of last update stored when item is saved (or linked to another item from another database).

Potential future features
* Get git add to work in doorstop for all databases (might have to be fixed in doorstop backend).
* Be able to group products and set input variables and expected results for these groups.
* Fix so that an buttons are moved when parts are hidden.

