# Before you start
In general, I recommend to use and follow this tutorial to install QGIS3 for APIS.

However, it might be the case that upgrading QGIS with the OSGeo4W installer does not properly work (as it happens for the APIS Database Computer when updating QGIS to 3.14.16 on 21-10-2020). The problem most likely is due to libraries from older installations. While it is recommended to remove the entire installation and make a fully clean installation, in this case it did not solve the problem (QGIS was compiled against GDAL 3.0.4 but was running against 3.0.2).

However, there were no problems on other computers, hence I recommend to follow the instructions below first. Only if there are problems with the installation follow the steps in the tutorial [Installation: QGIS3 Standalone (for APIS Plugin)](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/Installation:-QGIS3-Standalone-(for-APIS-Plugin)). In this case, delete the OSGeo4W folder (most likely installed on the C-Drive).

# Install OSGeo4W
1. Download OSGeo4W from [https://www.qgis.org/en/site/forusers/download.html](https://www.qgis.org/en/site/forusers/download.html)
2. Choose ***OSGeo4W Network Installer (64 bit)*** (or 32 bit if you have a 32 bit Windows)
3. run/open **osgeo4w-setup-x86_64.exe**
4. OSGeo4W Net Release Setup Program > select **Advanced Install** > Next
5. Choose A Download Source > select **Install from Internet** > Next
6. Select Root Install Directory > **No Changes** > Next
7. Select Local Package Directory > **No Changes** > Next
8. Select Your Internet Connection > **Direct Connection** > Next
9. Choose A Download Site > select **http://download.osgeo.org** > Next
10. From the ***Select packages*** screen, select the following for installation:
    * Desktop -> **qgis**: QGIS Desktop
    * Libs -> **python-pyqt5**: Python bindings for Qt5.
    * Libs -> **qt5-devel**: Qt5 headers and libraries
    * Libs -> **gdal-mrsid**: MrSID Raster Plugin for GDAL
    * Libs -> **hdf4**: The HDF4 library for ...
    * Libs -> **hdf5**: The HDF5 library for ...
    * Libs -> **gdal-hdf5**: HDF5 plugin for GDAL
    * Libs -> **python3-exifread**: ReadExif metadata from tiff and jpeg files.
    * Libs -> **exiv2**: Image metadata library
    * Libs -> **exiv2-tools**: Image metadata library (tools)
    * Libs -> **python3-pip**: The PyPA ...
    * Libs -> **python3-requests**: Python HTTP ...
    * Commandline_Utilities-> **python3-setuptools**: setuptools ...
    * [for dev: zib?]

11. To do so: use the Search Field (example for  Desktop -> **qgis**: QGIS Desktop):
    * Type ‘**qgis**’ into the **search field**
    * Open the the tree node for Desktop by clicking the **plus symbol (+)**
    * Look for the package **qgis: QGIS Desktop**
    * Click on ‘**Skip**’ and use the **latest version** of the package (might require multiple clicks).

12. **Repeat** this procedure for all packages you want to install. When selected all required packages continue with **Next**.

14. The installer suggests **additional packages (dependencies)**. Accept them (**Checkbox** lower left) and continue the installation with **Next**.
15. Accept all **Licence Agreements** > Next
16. **Download and Installation starts**. It might take a while and a few steps remain at the same progress (%) for a while - be patient :) When done click **Finish**.

# Install additional Python modules used by APIS
1.  To install additional python packages (e.g., PyPDF2 for printing), download and execute (double click) the CMD file: [apis_post_install_qgis3_osgeo4w.cmd](https://github.com/APIS-Luftbildarchiv/APIS3/blob/master/post_install/apis_post_install_qgis3_osgeo4w.cmd)
**Important:** when saving the CMD file (click the _raw_ button to get the file as plain text), make sure the extension is *.cmd and not *.txt! (Use All Files as file type in the save dialog and make sure the extension in the file name is correct).

2. Run the command **python -m pip install PyPDF2**

**Note:** In case an alternative installation directory has been selected for OSGeo4W please amend the CMD file respectively.

# APIS Plugin
Next, install and configure the [APIS Plugin](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/APIS-Plugin-(Install,-Upgrade,-Setup-Config))