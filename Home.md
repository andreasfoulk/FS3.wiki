# FS3 Overview

FS3 (Field Stats for QGIS 3.X) is a simple statistics plugin developed by Orden Aitchedji, McKenna Duzac, Andreas Foulk, and Tanner Lee.  This plugin was developed with the guidance of Brian Krzys as part of our Colorado School of Mines 2018 summer session.


### Features
* Statistical analysis of selected data
* Graphical representation of selected data

### File Descriptions
* .pylintrc
* fs3.py
* fs3.ui - the graphical user interface
* fs3Run.py
* fs3Stats.py - functions for statistics tab
* install.sh - bash script to install FS3 to QGIS
* layerFieldGetter.py - functions for getting data fields and layers to display in gui
* resources.py
* roundFunc.py - the rounding function
* unit_test
  * helperTests.py - tests for miscellanous functions (rounding, etc.)
  * statTests.py - tests for the statistical analysis functions whose results are displayed in the statistics tab

### Unit Tests
The unit tests can be run via command line using the following command:
```
python -m unit_test.statTests
```

### Pylint Check
Our program conforms with QGIS coding standards and the custom pylon file checks to confirm we match.  It can be run with the following command:
```
pylint FS3
```


