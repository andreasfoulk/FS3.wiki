# File Descriptions

### .pylintrc
Pylint to run against the code to keep it in line with QGIS standards

***

### fs3.py
Links the plugin to QGIS 
* FS3Plugin(object)
  * translation(self, stringToTranslate)
    * gets the strings to translate using the QT translation API
    * params: self, stringToTranslate
    * return: QCoreApplication.translate()
  * initGui(self)
    * (required method) used by QGIS to make the icon and the menu items for the plugin
    * params: self
  * unload(self)
    * (required method) used by QGIS to remove the plugin from the menu and toolbar
    * params: self
  * run(self)
    * acts as the entry point to the main program by creating and running an instance of the window
    * params: self

***

### fs3.ui
the graphical user interface

***

### fs3Graphs.py
TODO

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
* FS3NumericalStatistics(object)
  * initialize(self, inputArray, percentileArray)
    * runs all numerical analysis and stores outputs in class self variables
    * params: self, inputArray, percentileArray
  * roundNumericalStatistics(self, precision)
    * rounds all numerical analysis to a given precision
    * params: self, precision
* FS3CharacterStatistics(object)
  * initialize(self, inputArray, percentileArray)
    * runs all character analysis and stores outputs in class self variables
    * params: self, inputArray, percentileArray
  * roundCharacterStatistics(self, precision)
    * rounds all numerical analysis to a given precision
    * params: self, precision

* removeEmptyCells(inputArray)
  * function used to remove empty cells from a list
  * params: inputArray
  * return: outputArray
* itemCount(inputArray)
  * function used to calculate the number of items in an array
  * params: inputArray
  * return: itemCountReturn
* maxValue(inputArray)
  * function used to calculate the maximum value of an array
  * params: inputArray
  * return: maxValueReturn
* minValue(inputArray)
  * function used to calculate the minimum value of an array
  * params: inputArray
  * return: minValueReturn
* meanValue(inputArray)
  * function used to calculate the mean value of an array
  * params: inputArray
  * return: meanValueReturn
* medianValue(inputArray)
  * function used to calculate the median value of an array
  * params: inputArray
  * return: medianValueReturn
* modeValue(inputArray)
  * function used to calculate the mode value of an array
  * params: inputArray
  * return: modeValueReturn
* sumValue(inputArray)
  * function used to calculate the sum of all values in an array
  * params: inputArray
  * return: sumValueReturn
* stdDevValue(inputArray)
  * function used to calculate the standard deviation of an array
  * params: inputArray
  * return: stdDevValueReturn
* coeffVarValue(inputArray)
  * function used to calculate the coefficient of variation of an array
  * params: inputArray
  * return: coeffVarReturn
* percentileValues(inputArray, percentileArray)
  * function used to calculate the percentiles of a given array
  * params: inputArray, percentileArray
  * return: percentiles

***

### graphOptions.py
TODO

***

### graphOptions.ui
User interface for selecting and editing graph options

***

### fs3Unique.py
functions for the unique tab
* FS3Uniqueness(object)
  * initialize(self, inputArray)
    * initializes and sets all the class variables
    * params: self, inputArray
  * multiListHandler(self, inputArray)
    * handles the instance where inputArray has more than one list
    * params: self, inputArray
    * return: returnArray
  * roundUniqueness(seld, precision)
    * round unique values to a given precision
    * params: self, precision
* uniqueValues(inputArray)
  * return all instances of unique values
  * params: inputArray
  * return: valueList
* uniqueNumberOccurances(inputArray)
  * returns occurrence count of each unique value
  * params: inputArray
  * return: valueList
* uniquePercent(inputArray, numItems)
  * returns a percentage of occurrences for each unique value
  * params: inputArray, numItems
  * return: valueList

***

### install.sh
bash script to install FS3 to QGIS

***

### layerFieldGetter.py
functions for getting data fields and layers to display in gui
* LayerFieldGetter(object)
  * getVectorLayers()
    * get the current map layer loaded in to QGIS
    * return: layerList
  * getSingleLayer(layerName)
    * returns a single vector layer
    * params: layerName
    * return layer
  * getAllFields(layer)
    * returns the name of all fields for a given layer
    * params: layer
    * fieldLists
  * getNextField(layer, fieldName)
    * get the next field to work with
    * params: layer, fieldName
    * return: field
  * getPreviousField(layer, fieldName)
    * get the previous field to work with
    * params: layer, fieldName
    * return: field
  * getFieldType(layer, fieldName)
    * returns the selected field type
    * params: layer, fieldName
    * return: field.typeName()
  * getFieldLength(layer, fieldName)
    * returns the length of the selected field
    * params: layer, fieldName
    * return: field.length()
  * getFieldPrecision(layer, fieldName)
    * return the precision for the selected field
    * params: layer, fieldName
    * return: field.precision()

***

### resources.py
The icon that QGIS loads

***

### metadata.txt
This is information pulled by QGIS that displays for FS3 in the plugin library

***

### roundFunc.py
the rounding function
* decimalRound(toRound, numDec)
  * function used to round numbers to a given decimal value
  * params: toRound, numDec
  * return: correctDec

***