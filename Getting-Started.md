# Contents
1. [Database Management](#database-management)
    * [Adding New Catalogue Files](#adding-new-catalogue-files)
    * [Search for Entries](#search-for-entries)
    * [Edit or Update Entries](#edit-or-update-entries)
    * [Delete Entries](#delete-entries)
2. [Creating and Analyzing an Experiment](#creating-and-analyzing-an-experiment)
    * [Creating a New Experiment](#creating-a-new-experiment)
    * [Save Experiment Analysis](#save-experiment-analysis)
    * [Load an Experiment](#load-an-experiment)
    * [Analyzing your Experiment](#analyzing-your-experiment)
3. [Exporting Data](#exporting-data)
    * [Export Assignment Data](#export-assignment-data)
    * [Export Analysis Summary](#export-analysis-summary)
    * [Export Cleaned Lines](#export-cleaned-lines)



# Database Management
The SPECdata database consists of 3 types of entries - **known**, **artifact**, and **experiment**. 
<br>
* **Known**:      Represent molecules to be identified in an experiment spectrum
* **Artifact**:   Represent artifact readings to be identified in an experiment spectrum
* **Experiment**: Represent created experiments

Each entry type has associated **info**, that describes the entry, such as temperature, notes, and units. Corresponding  **peaks**, (frequency vs. intensity) are also associated with each entry. <br>

To **add** new catalog entries (known or artifact), use the **Import Files to Database** option in the main menu. To **add** new experiments, select the **New Experiment** option in the main menu. To manage the database, (edit, delete, or query) use the **Manage Database** option in the main menu. 

## Adding New Catalogue Files
1. At the Main Menu, select **Import Files to Database** <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/import_files/select_import_files.png)

2. Select files to be uploaded. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/import_files/file_selector.png)

3. **Add**, or **remove** selections. Select **Accept** to continue. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/import_files/selector.png))

4. Iterate through selections, adding data to each new entry. Select **OK** to continue, and **Cancel** to exit. <br> NOTE: _Entry names cannot have duplicates._ <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/import_files/add_entry.png)
## Search for Entries
1. At the Main Menu, select **Manage Database** <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_manage_database.png)
2. To view the entries in your database, look at the items listed in the **Molecule Entries** table in the center of the page. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/molecule_entries_highlighted.png)
3. Select an entry to see its corresponding **Info**, and **Peaks**. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_a_molecule.png)
4. Filter your entries, by using the **Filter** options on the left. Filter by category, frequency, temperature or experiment type. Select **Filter Results**, and the corresponding entries will display on the **Molecule Entries** table. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/filter_highlight.png)

## Edit or Update Entries
1. At the Main Menu, select **Manage Database** <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_manage_database.png)
3. Select an entry that you would like to update. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_a_molecule.png) 
4. Select the **Edit** icon on the top right side. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/edit_btn.png)
5. A **Edit Entry** window will appear. 
6. Edit the fields in the table <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/edit_entry_highlight_1.png)
7. Update the composition, using the **Composition Selector** or upload new data, by uploading a full or peak spectrum. (See Uploading data for details) <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/edit_entry_highlight_2.png)
9. Select **Save Changes** to save changes, or **Exit** to exit the without saving any changes made. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/edit_entry_highlight_3.png)

## Delete Entries
1. At the Main Menu, select **Manage Database** <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_manage_database.png)
3. Select an entry that you would like to delete. While holding the _Ctrl_ button, you may select multiple  entries to delete. <br><br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/select_a_molecule.png) 
4. Select the **delete button** (trash icon) on the top right side. <br> <br>
![](https://github.com/jnicoleoliveira/SPECData/blob/master/resources/tutorial/manage_database/delete_btn.png)




# Creating and Analyzing an Experiment
## Creating a New Experiment
## Save Experiment Analysis
## Load an Experiment
## Analyzing your Experiment




# Exporting Data
## Export Assignment Data
## Export Analysis Summary
## Export Cleaned Lines