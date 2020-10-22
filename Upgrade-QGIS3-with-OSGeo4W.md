# Upgrade QGIS
1. Download OSGeo4W from [https://www.qgis.org/en/site/forusers/download.html](https://www.qgis.org/en/site/forusers/download.html)
2. Choose ***OSGeo4W Network Installer (64 bit)*** (or 32 bit if you have a 32 bit Windows)
3. run/open **osgeo4w-setup-x86_64.exe**
4. OSGeo4W Net Release Setup Program > select **Advanced Install** > Next
5. Choose A Download Source > select **Install from Internet** > Next
6. Select Root Install Directory > **No Changes** > Next
7. Select Local Package Directory > **No Changes** > Next
8. Select Your Internet Connection > **Direct Connection** > Next
9. Choose A Download Site > select **http://download.osgeo.org** > Next
10. In the ***Select packages*** screen, you can see which libraries are going to be updated > Next
11. The installer suggests **additional packages (dependencies)**. Accept them (**Checkbox** lower left) and continue the installation with **Next**.
12. Accept all **Licence Agreements** > Next
13. **Download and Installation starts**. It might take a while and a few steps remain at the same progress (%) for a while - be patient :) When done click **Finish**

# Problem Solving
Sometimes the update does result in QGIS not properly running. Due to mix-ups with older libraries from prior installations.
Is this the case, it is recommended to delete the entire OSGeo4W folder (usually at C:\\OsGeo4W) and run a clean installation: [Installation: QGIS3 with OSGeo4W (for APIS Plugin)](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/Installation:-QGIS3-with-OSGeo4W-(for-APIS-Plugin)). If this does not help either follow the instructions of [Installation: QGIS3 Standalone (for APIS Plugin)](https://github.com/APIS-Luftbildarchiv/APIS3/wiki/Installation:-QGIS3-Standalone-(for-APIS-Plugin)).