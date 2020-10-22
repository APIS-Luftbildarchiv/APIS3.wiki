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

# APIS Plugin
Next, install and configure the [APIS Plugin](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/APIS-Plugin-(Install,-Upgrade,-Setup-Config))