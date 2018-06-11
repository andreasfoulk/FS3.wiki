# File Descriptions

### .pylintrc
pylint to run against the code to keep it in line with QGIS standards

***

### fs3.py

***

### fs3.ui
the graphical user interface

***

### fs3Run.py
opens the UI and runs the program
* FS3MainWindow(QMainWindow, FORM_CLASS)
  * openGraphOptions
    * opens the graph options window
    * params: self
  * refresh(self)
    * reloads the data
    * params: self
  * percentile25Update(self)
    * fills LineEdit with "25, 50, 75, 100" when button pressed
    * params: self
  * percentile10Update(self)
    * fills LineEdit with "10, 20, 30, ... 100" when button pressed
    * params: self
  * percentile5Update(self)
    * fills LineEdit with "5, 10, 15, ... 100" when button pressed
    * params: self
  * percentileHighEndUpdate(self)
    * fills LineEdit with "50, 80, 95" when button pressed
    * params: self
  * percentileTextChanged(self)
    * tokenize percentile display
    * params: self
  * handleLimitSelected(self)
    * handles limit to selected checkbox
    * params: self
  * handleEditModeChecked(self)
    * edit mode trigger within plugin UI
    * params: self
  * editingStartedQGIS(self)
    * handles events when in edit mode
    * params: self
  * editingStoppedQGIS(self)
    * handles events when out of edit mode
    * params: self
  * attributeCellChanged(self, row, column)
    * handles updates in case of change in edit mode
    * params: self, row, column
  * handleDataSortSignal(self)
    * handles proper sorting of statistic data
    * params: self
  * handleUniqueSortSignal(self)
    * handles proper sorting of unique data
    * params: self
  * handleSelectionChanged(self)
    * updates on new selection
    * params: self
  * handleDecimalChanged(self)
    * handles decimal selection box
    * params: self
  * refreshLayers(self)
    * reload the layer comboBox with the current content of the layers list
    * params: self
  * refreshFields(self)
    * refresh the fields comboBox with the current content of the fields list
    * params: self
  * refreshAttributes(self)
    * refresh the table content with corresponding layer and field selection
    * params: self
  * createNumericalStatistics(self, inputArray)
    * method that instantiates numerical statistics and initializes them
    * params: self, inputArray
    * return: numericalStatistics
  * createCharacterStatistics(self, inputArray)
    * method that instantiates character statistics and initializes them
    * params: self, inputArray
    * return: characterStatistics
  * createUniqueness(self, inputArray)
    * method that instantiates uniqueness class initializes it
    * params: self, inputArray
    * return: uniqueness
  * refreshStatistics(self, fields, stats)
    * method that updates the statistics table
    * params: self, field, stats
  * handleStatisticsColor(self)
    * method implements zebra striping of table rows
    * params: self
  * refreshUnique(self, fields, unique)
    * method that updates the unique table
    * params: self, fields, unique
  * refreshGraph(self)
    * method that updates the graph displayed
    * params: self
* MyTableWidgetItem(QTableWidgetItem) 
  * \__lt__(self, other)
    * used to overload '<' operator so that the table will properly sort numerically and alphabetically
    * params: self, other

***

### fs3Stats.py
functions for statistics tab

***

### fs3Unique.py
functions for the unique tab

***

### install.sh
bash script to install FS3 to QGIS

***

### layerFieldGetter.py
functions for getting data fields and layers to display in gui

***

### resources.py

***

### roundFunc.py
the rounding function

***

### unit_test
* helperTests.py - tests for miscellanous functions (rounding, etc.)
* statTests.py - tests for the statistical analysis functions whose results are displayed in the statistics tab
* uniqueTests - tests for the functions in fs3Unique whose results are displayed in the unique tab