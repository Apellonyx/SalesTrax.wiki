# Welcome to the _SalesTrax_ wiki!
---
## Installation:
1. Install Python 3.11.2 if it is not already installed (this should install `pip` as well).
2. Download the project's files by clicking the "**<> Code**" button on the primary GitHub repository page and then choosing "**Download ZIP**" from the dropdown menu.
3. Unzip the file using "**Extract All...**" from the right-click context menu.
4. Navigate to the location of the extracted project and open an instance of the Windows Command Prompt in the same folder where the `requirements.txt` file is located.
5. Run the following line from the Command Prompt:
```
pip install -U -r requirements.txt
```
6. Wait for `pip` to complete installation of the _SalesTrax_ requirements.
7. To run _SalesTrax_, just double-left-click `main.py`.
---
## Getting Started:
To load a file into _SalesTrax_, simply click "Load File..." from the "File" menu and navigate to the intended file. The following formats are supported:
- CSV (Comma Separated Values)
- ODS* (Open Document Spreadsheet)
- XLS (Excel Worksheet, 2003 or earlier)
- XLSB (Excel Binary Workbook)
- XLSM (Macro-Enabled Excel Workbook)
- XLSX (Excel Workbook, 2007 or later)  
*_Note: ODS is only available if `odfpy` Python library is installed. If the installation instructions above were used, this requirement will be met; otherwise, you will need to install `odfpy` on your system to load and write ODS files._  

Upon loading a new file, each line of the source spreadsheet will be normalized to program defaults. If the source document contains _both_ "Time" and "Date" columns, they will be combined and replaced with "Timestamp" to facilitate sorting. The following list illustrates other default header replacements:
- "Location" will replace any of the following:
  - "Area"
  - "District"
  - "Location ID"
  - "Location Number"
  - "Region"
  - "Shop"
  - "Site"
  - "Store"
  - "Store ID"
  - "Store Number"
  - "Venue"
- "Employee" will replace any of the following:
  - "Account"
  - "Cashier"
  - "Clerk"
  - "Rep"
  - "Representative"
  - "Sales Rep"
  - "Sales Representative"
  - "Salesman"
  - "Salesperson"
  - "Worker"
- "Product" will replace any of the following:
  - "Description"
  - "Item"
  - "Merch"
  - "Merchandise"
- "Department" will replace any of the following:
  - "Category"
  - "Product Category"
  - "Product Type"
  - "Type"
- "Count" will replace any of the following:
  - "Qty"
  - "Quantity"
  - "Units"
- "Cost" will replace any of the following:
  - "Price"
  - "Rate"
  - "Unit Cost"
  - "Unit Price"
- "Total" will replace any of the following:
  - "Grand Total"
  - "Gross"
  - "Gross Total"
  - "Net"
  - "Net Total"
  - "Result"
  - "Sum"
- Any columns with a header not represented above will be imported as-is.
- If the source document contains any two of the following columns (post-renaming) but not all of the following, the missing column will be inserted and its contents will be auto-calculated:
  - "Cost"
  - "Count"
  - "Total"

Records will then be checked for completion and accuracy. If there are any empty cells, the entire record will be invalidated; it will still be loaded into the program, but it will be highlighted in red and cannot be exported into an output file until it has been completed. The same will occur if the record contains "Cost", "Count", and "Total" columns with incorrect calculations (that is, if "Cost" x "Count" != "Total", the record will be invalidated). Correcting the math error will validate the record (assuming it doesn't fail other validation checks). After validation, any valid records will be marked as "Temporary", while invalid records will be marked as "Invalid".

---

## Sorting and Filtering:
Sorting is activated by simply clicking the column header by which you wish to sort. Clicking once will sort the entire table by that column, in ascending order, with any empty cells in that column being placed at the bottom of the sorted list. Clicking a second time will reverse the sort to descending order, with any empty cells in that column being placed at the top instead. If you wish to disable any custom sorting, simply choose "Toggle Filter..." from the "View" menu.

At this time, filtering is only supported for record statuses (that is, you can filter out "Saved", "Temporary", "Deleted", or "Invalid" records). An option for each record status is included in the "View" menu. To filter hidden records back into the table, simply choose the "Hide * Records" option a second time, and they will be added back to the table. As with sorting, selecting the "Toggle Filter..." option will deactivate all active filters at once, returning the table to its default sorting algorithm with all records visible.

---

## Record Selection:
As expected, clicking any record in the table will select it. Multiple selection, however, requires the use of keybindings.
- "Shift + Left Mouse Button" will select all records between the starting location and the ending location.
- "Control + Left Mouse Button" will select s non-adjacent record or deselect a record that is already selected.
- "Control + A" will select all records that are not currently hidden by filters.
- "Control + D" will deselect all records.
- "Control + E" will invert the current selection, selecting all records that are currently unselected and deselecting all records that are currently selected.

---

## Record Status Modification:
To prepare a record for export into an output file, it will need to be given the "Saved" status, which can occur in one of two ways:
- Choosing "Commit All" from the "Edit" menu will save **all** records that are currently marked as "Temporary"
  - The keybinding for this interaction is "Shift + Enter"
- Select the records you wish to save (multiple selection is supported), and then choose "Commit Selected" from the "Edit" menu
  - The keybinding for this interaction is "Enter"

New records cannot be loaded into _SalesTrax_ until all "Temporary" records have been processed. Records you do not wish to export into an output file can be excluded by giving them the "Deleted" status, which can occur in one of two ways:
- Choosing "Reject All" from the "Edit" menu will delete **all** records that are currently marked as "Temporary"
  - The keybinding for this interaction is "Shift + Delete"
- Select the records you wish to exclude (multiple selection is supported), and then choose "Reject Selected" from the "Edit" menu
  - The keybinding for this interaction is "Delete"

Deleted records remain loaded in _SalesTrax_ to support restoration in the case of accidental deletion. To restore a deleted record, simply select it (multiple selection is supported), and then choose "Commit Selected" (or press the "Enter" key). Conversely, if you wish to remove it from _SalesTrax_ permanently, simply select it and then choose "Reject Selected" (or press the "Delete" key) a second time.

Upon loading subsequent files, each record will be checked for duplication. If an imported record is already represented in _SalesTrax_, it will be excluded from import. At the current time, corrections to "Invalid" records cannot yet be detected, so corrected records will still be imported, but they will not replace their "Invalid" counterpart already loaded into the program. This functionality is planned for inclusion in a later update.

---

## Custom Validation Schemata:
Through the use of the "Validation Control" window, you can define custom validation criteria for your records. Simply click on any of the options under the "Lists" menu, and this will open the "Validation Control" window. From there, you can decide the fields for which you wish to enforce string validation, including only the "Employee", "Location", and "Department" fields for now (this may be expanded in later updates). String validation means that any record that doesn't have an accepted value in a particular field will be automatically invalidated.

While this was originally designed to be a means of detecting spelling and capitalization errors and other typos in string fields, it can also be used to great effect as a form of blacklist/whitelist filtering, especially when used with the "Auto-Populate" functionality.

To set up the system as a blacklist, first click the "Auto-Populate" button in the tab you wish to define. This will fill that tab's validation list with every unique entry that is currently loaded into the associated field. From there, you can click on the entries you wish to remove from the document, and then click the "Delete Entry" button to remove it from the list. After closing the "Validation Control" window, _SalesTrax_ will re-evaluate and invalidate all records containing strings you removed from the list, leaving only those that were still present in the validation list.

To set up the system as a whitelist, simply add those values you wish to validate. For example, if you want to include only those records with "Alice" and "Bob" in the "Employee" field, click on the "Employees" tab, type "Alice" into the entry box near the bottom, and click "Add New Entry," and then repeat the process with "Bob". After you've adjusted the list to your specifications, just close the window, and _SalesTrax_ will re-evaluate all of the currently loaded records.

If you decide not to use the system at all for one or more validation fields, simply open the "Validation Control" window to that field's tab and remove all entries from the validation list. This will toggle off the entire system for that field, restoring all of the records it had previously invalidated.

* _Note: When invalid records are re-validated due to list updates in the "Validation Control" tab, they will be restored to the document with "Temporary" status, regardless of whatever status they may have had prior to invalidation. At the moment, there is no way to restore them to their previous status; records will **always** be "Temporary" upon re-validation._

---

## Record Modification:
The values in each cell can be modified per-record by double-left-clicking any individual record (multiple-selection is not supported). This will open a top-level window in which the record's individual cells can be modified. Then click "Accept" to accept the changes, or "Cancel" to revert them. Note that modifying a record will re-evaluate it for completion and mathematical accuracy.

---

## Data Visualization:
To visualize data in graphical format, simply choose one of the options under the "Generate" menu (at this time "Pie Chart" is not yet functional). This will open the "Chart Generation" window, from which you can determine the data you wish to include. First, select the type of chart you wish to generate. Then select a value for the X-Axis of the chart, which will auto-populate the other two combo-boxes with compatible options. Choosing a column to use for the Y-Axis is required, but rounding is both optional and only available when the X-Axis datatype is either a timestamp or a floating-point value. Once you are satisfied with your selection, simply press "OK" to generate the chart figure.

A toolbar will appear below the bottom-left corner of the chart, from which you can zoom, pan, or save the figure to disk. When you are finished, you can generate another chart using different datasets or you can return to the table view by clicking the "Cancel" button.