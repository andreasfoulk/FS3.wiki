### Languages Currently Supported
* English
* French
* Spanish

### Instructions for adding additional language support:
1. Add the translation file(your_plugin_ + language + .ts) to the Qt Project file(fs3.pro) located in the (i18n) directory.
   * WARNING: Language loading will fail with an incorrect naming format
   * Use 2 letters shortcut for the language (it for Italian, de for German, etc…)

2. Use `pylupdate5 fs3.pro` cmd on the command line.  
   * The (.ts) file should then be created within the i18n directory.

3. The .ts file can then be manually edited or using QT5 Linguist found in the Qt5-Dev-tools package
   * Check out useful Qt Linguist documentation [here](http://doc.qt.io/archives/qt-4.8/linguist-manager.html) and [here](http://doc.qt.io/archives/qt-4.8/linguist-translators.html).

4. Use `lrelease fs3_fr.ts` to convert a single .ts file or `lrelease fs3.pro` to convert all XML based file to a compiled QM format.
   * The (.qm) file should then be created within the i18n directory.

5. Additional documentation [here](https://docs.qgis.org/testing/en/docs/pyqgis_developer_cookbook/plugins.html) .
