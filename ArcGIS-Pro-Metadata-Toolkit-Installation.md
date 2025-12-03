```
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          10/24/2025
ArcGIS Pro:    3.6
Visual Studio: 2022
```

This topic explains how to install and uninstall ArcGIS Pro Metadata Toolkit.

**In this topic**
* [Install ArcGIS Pro Metadata Toolkit 3.6](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#install-arcgis-pro-metadata-toolkit-36)
* [Install ArcGIS Pro Metadata Toolkit 3.3](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#install-arcgis-pro-metadata-toolkit-33)
* [Uninstall ArcGIS Pro Metadata Toolkit](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#uninstall-arcgis-pro-metadata-toolkit)

***

## Install ArcGIS Pro Metadata Toolkit 3.6[](#install-arcgis-pro-metadata-toolkit-for-.net)
The ArcGIS Pro Metadata Toolkit template is available as a Visual Studio extension (.vsix file). You do not need administrative access or elevated user permissions to install ArcGIS Pro Metadata Toolkit.

Some things to keep in mind: ArcGIS Pro Metadata Toolkit requires Visual Studio 2022. Make sure you search for the ArcGIS Pro Metadata Toolkit inside Visual Studio 2022 or you may find an older version of the Metadata Toolkit. Also ensure you have .NET 8 or higher installed. There will not be an update notification from Visual Studio even if you have a previous version of the SDK installed and "Automatic updates" turned on.

To install ArcGIS Pro Metadata Toolkit 3.6 for .NET, complete the following steps:

1. Start Visual Studio.

2. In the **Extensions** menu, choose **Manage Extensions**. This will bring up the Manage Extensions dialog. In the dialog box, search for ArcGIS Pro Metadata Toolkit. Click **Online** on the left and click **Visual Studio Marketplace**.

    [[/Images/metadata-marketplace-default.png\|Visual Studio Marketplace]]

3. Type ArcGIS Pro in the search box in the upper right corner of the **Manage Extensions** dialog box and press Enter. ArcGIS Pro Metadata Toolkit will appear in the search results list along with other ArcGIS Pro SDK packages.

    [[/Images/metadata-marketplace-search.png\|ArcGIS Pro SDK Search]]

4. Click ArcGIS Pro Metadata Toolkit in the search results list and click the **Download** button.

5. The ArcGIS Pro Metadata Toolkit will be scheduled for install when Visual Studio windows are closed. Click Close to dismiss the dialog box, and exit Visual Studio.

6. The VSIX Installer dialog will appear. Click **Modify** to install ArcGIS Pro Metadata Toolkit. Proceed with the VSIX Install wizard to complete the installation.

    ![ArcGIS Pro SDK Install](https://user-images.githubusercontent.com/71778178/200086866-df902113-dc0d-43f7-964e-3578ceaecc3d.png)

7. Verify that the ArcGIS Pro Metadata Toolkit is installed in Visual Studio. Click the Create a new project option on the Visual Studio start window.

    [[/Images/metadata-create-new-project.png\|Visual Studio 2022 Start Page]]

    Filter the available Project templates to show only the ArcGIS Pro SDK project types. Click the Project Type menu in the upper-right corner. Scroll down in the list of project types and click ArcGIS Pro SDK. ArcGIS Pro Metadata Toolkit should be included in the list.

    [[/Images/metadata-create-metadata-toolkit-from-template.png\|Visual Studio 2022 Project Templates]]

Note: After installation, the **Manage Extensions** dialog box can be used to enable, disable, update, or uninstall ArcGIS Pro Metadata Toolkit and other ArcGIS Pro SDK for .NET packages.

See [Build your first ArcGIS Pro metadata editor add-in](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in) to learn how to create add-ins to customize and extend ArcGIS Pro.

## Install ArcGIS Pro Metadata Toolkit 3.3[](#install-arcgis-pro-metadata-toolkit-for-.net)

The ArcGIS Pro Metadata Toolkit Visual Studio extension has been updated in Visual Studio Marketplace to version 3.4. Any previous installations of the extension in Visual Studio will automatically update to version 3.4 unless automatic updates have been turned off. The steps below will guide you through the process of turning off automatic updates and install the appropriate version to create an add-in for ArcGIS Pro 3.3.

To install ArcGIS Pro Metadata Toolkit 3.3 for .NET, complete the following steps:

1. Download the [ArcGIS Pro Metadata Toolkit 3.3.0.36056](https://github.com/Esri/arcgis-pro-metadata-toolkit/releases/tag/3.3.0.52636) .vsix file from the ArcGIS Metadata Toolkit release page.

2. Because Visual Studio automatically updates extensions, you must first ensure the ArcGIS Pro Metadata Toolkit is installed and later configure the extension to prevent automatic updates. Choose the appropriate step based on your current configuration.
    - **First Time Installation:** For first time installers targeting ArcGIS Pro 3.3, ensure a version of the extension is installed by following the [same installation instructions as for ArcGIS Pro 3.4](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/ArcGIS-Pro-Metadata-Toolkit-Installation#install-arcgis-pro-metadata-toolkit-34) once. Afterwards, continue with the remaining steps below starting with step 3.
    - **Previously Installed ArcGIS Pro Metadata Toolkit:** If the ArcGIS Pro Metadata Toolkit extension is already installed on the desired machine, continue with the steps below to disable automatic updates.

3. Open Visual Studio.
4. Open the dialog box that lets you manage extensions in Visual Studio. Click the **Extensions** menu and click **Manage Extensions**. The Manage Extensions dialog box opens.
5. Click **Installed** on the left and click **All**.
6. Click the ArcGIS Pro Metadata Toolkit package in the list. Uncheck the **Automatically update this extension** checkbox and click the **Uninstall** button.
7. Close Microsoft Visual Studio to allow the ArcGIS Pro Metadata Toolkit 3.4 extension to be uninstalled.
8. Double-click the downloaded ArcGIS Pro Metadata Toolkit 3.3 .vsix file. The VSIX installer dialog will appear. Click **Modify** to install ArcGIS Pro Metadata Toolkit. Proceed with the VSIX install wizard to complete the installation.

    ![ArcGIS Pro SDK Install](https://user-images.githubusercontent.com/71778178/200086866-df902113-dc0d-43f7-964e-3578ceaecc3d.png) 

9. Verify that the ArcGIS Pro Metadata Toolkit is installed in Visual Studio. Click the Create a new project option on the Visual Studio start window.

    [[/Images/metadata-create-new-project.png\|Visual Studio 2022 Start Page]]

    Filter the available Project templates to show only the ArcGIS Pro SDK project types. Click the Project Type menu in the upper-right corner. Scroll down in the list of project types and click ArcGIS Pro SDK. ArcGIS Pro Metadata Toolkit should be included in the list.

    [[/Images/metadata-create-metadata-toolkit-from-template.png\|Visual Studio 2022 Project Templates]]

## Uninstall ArcGIS Pro Metadata Toolkit[](#uninstall-arcgis-pro-metadata-toolkit)
1. Start Visual Studio.
2. Open the dialog box that lets you manage extensions in Visual Studio. Click the **Extensions** menu and click **Manage Extensions**. The Manage Extensions dialog box opens.
3. Click **Installed** on the left and click **All**.
4. Click the ArcGIS Pro Metadata Toolkit package in the list and click the **Uninstall** button.

    [[/Images/metadata-toolkit-uninstall.png\|ArcGIS Pro Metadata Toolkit Uninstall]]
