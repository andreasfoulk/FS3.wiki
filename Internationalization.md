### Languages Currently Supported
* English
* French
* Spanish

### Instructions for adding additional language support:
1. Add the translation file(fs3_fr.ts) to the Qt Project file(fs3.pro) located in the (i18n) directory.
2. Use `pylupdate5 fs3.pro` cmd on the command line.  
   * The (.ts) file should then be created within the i18n directory.
   * Example .ts file 
`
    <?xml version="1.0" encoding="utf-8"?>
    <!DOCTYPE TS>
    <TS version="2.1" language="fr" sourcelanguage="en_US">
    <context>
        <name>Dialog</name>
        <message>
            <location filename="../graphOptions.ui" line="14"/>
            <source>Dialog</source>
            <translation>Dialogue</translation>
        </message>
`
3. The .ts file can then be manually edited or using QT5 Linguist found in the Qt5-Dev-tools package

