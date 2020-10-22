# Connect the APIS Plugin Repository with QGIS
_The latest version of APIS for QGIS is available online for updating. Therefore the Plugin Repository has to be connected with the Plugin Manager._
In QGIS:
1. Plugins > Manage and Install Plugins … 
2. Settings
3. At the Bottom click Add…
4. Name: APIS QGIS Plugin Repository (or: APIS)
5. URL: http://digitalcartography.org/qgisplugins/plugins.xml
6. OK

# Install APIS Plugin
In QGIS:
1. Plugins > Manage and Install Plugins … 
2. All > Search: “APIS”
3. Select APIS > Upgrade plugin

# Setup the Configuration of APIS in QGIS
In QGIS:
1. Database > APIS > Einstellungen (or use the wrench-icon in the interface)
2. Open the filedialog with the ‘...’-icon > Select the APIS INI Config File + OK
3. Finally, make sure to load the Image Registry (contains all available Images/Orthos/HiRes Information) (after loading the INI file it a prompt appears; otherwise use the button in the settings dialog)

**APIS INI Config file:** Different APIS versions have different INI files! The latest INI files are currently on `D:\APIS4QGIS\..._v3.ini` of the APIS Computer. Or available here: https://raw.githubusercontent.com/APIS-Luftbildarchiv/APIS3/master/config/config_apis_server_v3.ini (When saving the INI file, make sure the extension is *.ini and not *.txt! (Use All Files as file type in the save dialog and make sure the extension in the file name is correct).
**To allow APIS to run as intended, make sure to change all the paths in the INI file accordingly.**
