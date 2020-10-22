# Install OSGeo4W
1. Download OSGeo4W from [https://www.qgis.org/en/site/forusers/download.html](https://www.qgis.org/en/site/forusers/download.html)
2. Choose ***OSGeo4W Network Installer (64 bit)*** (or 32 bit if you have a 32 bit Windows)
3. run/open osgeo4w-setup-x86_64.exe
4. Advanced Install > Next
5. Install from Internet > Next
6. Select Root Install Directory > no changes > Next
7. Select Local Package Directory > no changes > Next
8. Direct Connection > Next
9. Choose Download Site (select the only available one, http://download.osgeo.org) > Next
10. From the ***Select packages*** screen, select the following for installation:
    * Desktop -> qgis: QGIS Desktop
    * Libs -> qt4-devel
    * Libs -> setuptools
    * Libs -> gdal-mrsid (mrsid support for qgis)
    * Libs -> pyexiv2 (used for exif read/write)

11. To do so: use the Search Field (example for  Desktop -> qgis: QGIS Desktop):
    * Type ‘qgis’ into the Search Field
    * Open the Tree Desktop (+)
    * Look for the package qgis: QGIS Desktop
    * Click on ‘Skip’ and use the newest available version of the package

12. Do the Same for Libs -> qt4-devel, Libs -> setuptools, Libs -> gdal-mrsid, Libs-> pyexiv2
13. Next
14. The installer suggests additional packages (dependencies). Accept them (CheckBox lower left) and continue the install with Next.
15. Accept Licence Agreements > Next
16. Finish

# Install additional Python Packages
1. Open the OSGeo4W Shell (Desktop or under C:\OSGeo4W64\OSGeo4W.bat)
2. Download and install pip:
    * type command: easy_install pip
    * Enter
3. Download and install PyPDF2 (For PDF Merging):
    * type command: python -m pip install PyPDF2
    * Enter

# Connect the APIS Plugin Repository with QGIS
The APIS Plugin Repository has to be connected with the Plugin Manager.

Open QGIS:

1. Plugins > Manage and Install Plugins … 
2. Settings
3. At the Bottom click Add…
    - Name: APIS QGIS Plugin Repository
    - URL: http://digitalcartography.org/qgisplugins/plugins.xml
    - OK

# Install APIS Plugin
In QGIS:

1. Plugins > Manage and Install Plugins … 
2. All > Search: “APIS”
3. Select APIS > Install plugin

# Setup the Configuration of APIS in QGIS
In QGIS:

1. Database > APIS > Einstellungen (or use the wrench-icon in the interface)
2. Open the Filedialog with the ‘...’-icon > Select the APIS INI Config File (Example File: https://github.com/APIS-Luftbildarchiv/APIS/blob/master/apis_config_server.ini)
3. Finally make sure to load the Image Registry (contains all available Images/Orthos/HiRes Information)

