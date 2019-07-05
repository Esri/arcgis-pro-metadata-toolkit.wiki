```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          7/3/2019
ArcGIS Pro:    2.4
Visual Studio: 2017, 2019
```

This topic explains how to install and uninstall ArcGIS Pro Metadata Toolkit.

**In this topic**
* [Install ArcGIS Pro Metadata Toolkit](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#install-arcgis-pro-metadata-toolkit)
* [Uninstall ArcGIS Pro Metadata Toolkit](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#uninstall-arcgis-pro-metadata-toolkit)

***

## Install ArcGIS Pro Metadata Toolkit[](#install-arcgis-pro-metadata-toolkit-for-.net)
The ArcGIS Pro Metadata Toolkit template is available as a Visual Studio extension (.vsix file). You do not need administrative access or elevated user permissions to install ArcGIS Pro Metadata Toolkit.

To install ArcGIS Pro Metadata Toolkit, complete the following steps:

1. Start Visual Studio.
2. Open the dialog box that lets you add extensions to Visual Studio.
* _Visual Studio 2017:_ Click the **Tools** menu and click **Extensions and Updates**. The Extensions and Updates dialog box opens.
* _Visual Studio 2019:_ Click the **Extensions** menu and click **Manage Extensions**. The Manage Extensions dialog box opens.

3. In the **Extensions and Update** _(Visual Studio 2017)_ or **Manage Extensions** _(Visual Studio 2019)_ dialog box, search for ArcGIS Pro Metadata Toolkit. Click **Online** on the left and click **Visual Studio Marketplace**.

    ![Visual Studio Marketplace](https://camo.githubusercontent.com/1a9848e9e9dfc351f94afdfe34711b959827ea6e/687474703a2f2f457372692e6769746875622e696f2f6172636769732d70726f2d73646b2f696d616765732f496e7374616c6c6174696f6e2d496e737472756374696f6e732f4f6e6c696e655f4f7074696f6e312e706e67 "Visual Studio Marketplace")

4. Type ArcGIS Pro in the search box in the upper right corner of the **Extensions and Update** _(Visual Studio 2017)_ or **Manage Extensions** _(Visual Studio 2019)_  dialog box and press Enter. ArcGIS Pro Metadata Toolkit will appear in the search results list along with other ArcGIS Pro SDK packages.

    ![ArcGIS Pro SDK Search](https://github.com/Esri/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/ArcGIS_Pro_SDK_Search.png "ArcGIS Pro SDK Search")

5. Click ArcGIS Pro Metadata Toolkit in the search results list and click the **Download** button.

6. The ArcGIS Pro Metadata Toolkit will be scheduled for install when Visual Studio windows are closed. Click Close to dismiss the dialog box, and exit Visual Studio.

7. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro Metadata Toolkit. Proceed with the VSIX Install wizard to complete the installation.

    ![ArcGIS Pro SDK Install](https://github.com/Esri/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/ArcGIS_Pro_Metadata_Toolkit_Installer.png "ArcGIS Pro SDK Install")

8. Verify that the ArcGIS Pro Metadata Toolkit is installed in Visual Studio.
* _Visual Studio 2017:_ Click the **File** menu and click **New > Project**. In the **New Project** dialog box, click **Installed > Visual C# > ArcGIS** on the left. ArcGIS Pro Metadata Toolkit should be included in the list of New Project templates that are available for Visual C#. 

    ![ArcGIS Pro Metadata Toolkit Template](https://github.com/Esri/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/verify_toolkit_installed.png "ArcGIS Pro Metadata Toolkit Template")

* _Visual Studio 2019:_ Click the Create New Project option on the Visual Studio start window.

    ![Visual Studio 2019 Start Page](https://camo.githubusercontent.com/a746ee3c6c73746b82257e2ea52605291a665805/68747470733a2f2f4172634749532e6769746875622e696f2f6172636769732d70726f2d73646b2f696d616765732f496e7374616c6c6174696f6e2d496e737472756374696f6e732f4372656174654e657750726f6a6563745f5653323031392e706e67 "Visual Studio 2019 Start Page")

    Filter the available Project templates to show only the ArcGIS Pro SDK project types. Click the Project Type menu in the upper-right corner. Scroll down in the list of project types and click ArcGIS Pro SDK. ArcGIS Pro Metadata Toolkit should be included in the list.

    ![Visual Studio 2019 Project Templates](https://camo.githubusercontent.com/c84b64cc7ec813ed5ca2e6a4843a890ea6afdb68/68747470733a2f2f4172634749532e6769746875622e696f2f6172636769732d70726f2d73646b2f696d616765732f496e7374616c6c6174696f6e2d496e737472756374696f6e732f4172634749535f50726f5f416464696e735f5653323031392e706e67 "Visual Studio 2019 Project Templates")

Note: After installation, the **Extensions and Update** _(Visual Studio 2017)_ or **Manage Extensions** _(Visual Studio 2019)_ dialog box can be used to enable, disable, update, or uninstall ArcGIS Pro Metadata Toolkit and other ArcGIS Pro SDK for .NET packages.

See [Build your first ArcGIS Pro metadata editor add-in](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.

## Uninstall ArcGIS Pro Metadata Toolkit[](#uninstall-arcgis-pro-metadata-toolkit)
1. Start Visual Studio.
2. Open the dialog box that lets you manage extensions in Visual Studio.
* _Visual Studio 2017:_ Click the **Tools** menu and click **Extensions and Updates**. The Extensions and Updates dialog box opens.
* _Visual Studio 2019:_ Click the **Extensions** menu and click **Manage Extensions**. The Manage Extensions dialog box opens.
3. Click **Installed** on the left and click **All**.
4. Click the ArcGIS Pro Metadata Toolkit package in the list and click the **Uninstall** button.

    ![ArcGIS Pro Metadata Toolkit Uninstall](https://github.com/Esri/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/ArcGIS_Pro_Metadata_Toolkit_Uninstall.png "ArcGIS Pro Metadata Toolkit Uninstall")
