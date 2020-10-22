# Before you start
In general, I recommend to use and follow the Tutorial [Installation: QGIS3 with OSGeo4W (with APIS Plugin)](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/Installation:-QGIS3-with-OSGeo4W-(for-APIS-Plugin)).

However, it might be the case that upgrading QGIS with the OSGeo4W installer does not properly work (as it happens for the APIS Database Computer when updating QGIS to 3.14.16 on 21-10-2020). The problem most likely was due to libraries from older installations. While it is recommended to remove the entire installation and make a fully clean installation, in this case it did not solve the problem (QGIS was compiled against GDAL 3.0.4 but was running against 3.0.2).

However, there were no problems on other computers, hence I recommend to follow the instructions of [Installation: QGIS3 with OSGeo4W (with APIS Plugin)](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/Installation:-QGIS3-with-OSGeo4W-(for-APIS-Plugin)) first. Only if there are problems with the installation follow the steps in this document. In this case, delete the OSGeo4W folder (most likely installed on the C-Drive).

# Install QGIS (Standalone)
1. Download QGIS Standalone Installer (Latest release) from https://www.qgis.org/en/site/forusers/download.html
2. Under Latest release (richest on features) choose ***QGIS Standalone Installer Version 3.X (64 bit)*** (or 32 bit if you have a 32 bit Windows)
3. Run the installer (e.g., QGIS-OSGeo4W-3.14.16-2-Setup-x86_64.exe)
4. The Setup Wizard starts up > Next
5. License Agreement > I Agree
6. Choose Install Location: Use default folder > Next
7. Choose Components: Leave as is > Install
8. When done > Finish

# Install additional Python modules used by APIS
1. Close QGIS if open
2. Download the file: [apis_post_install_qgis3_standalone.cmd](https://github.com/APIS-Luftbildarchiv/APIS3/blob/master/post_install/apis_post_install_qgis3_standalone.cmd) **Important:** when saving the CMD file (click the _raw_ button to get the file as plain text), make sure the extension is *.cmd and not *.txt! (Use All Files as file type in the save dialog and make sure the extension in the file name is correct).
3. Depending on the QGIS Version installed you might have to edit the bat file
4. Open the bat file in a text editor (e.g. Sublime Text, Nodepad++, etc.)
5. Update all the paths (see below) according to your QGIS installation. Most likely you have to update the QGIS version (compare to your file explorer) and maybe the Python version (e.g. Python38). Make sure the spaces are correct (between QGIS and the number)
```
SET PYTHONHOME=C:\Program Files\QGIS 3.14\apps\Python37
SET PYTHONPATH=C:\Program Files\QGIS 3.14\apps\Python37\lib
SET PATH=%PYTHONHOME%;%PYTHONHOME%\Scripts;C:\Program Files\QGIS 3.14\bin;%PATH%
cmd.exe
```
5. Save your edits and close the text editor
6. Run the cmd file as an administrator (right click on the bat file and 'Run as Administrator'). If Windows Defender shows a warning, execute the file anyway.
7. In the command prompt run the command: **python -m pip install PyPDF2**

# Manually Install Exiv2 (to use EXIF Export/XMP writing in Image Dialog)
_This step is only required to use the EXIF Export functionality in the Image Selection List Dialog._
1. Close QGIS if open
2. Download Exiv2 build from: https://www.exiv2.org/download.html (Under Builds select: **2019msvc64 64 bit shared libraries (zip file)**)
3. Unpack zip file
4. Within the extracted exiv2 folder **select and copy** (`Ctrl/Strg + C`) the folders **`bin`**, **`include`**, and **`lib`**
5. Navigate to your QGIS installation folder (e.g., `C:\Program Files\QGIS 3.14`) and paste (`Ctrl/Strg + V`). Replace any existing files.

# APIS Plugin
Next, install and configure the [APIS Plugin](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/APIS-Plugin-(Install,-Upgrade,-Setup-Config))