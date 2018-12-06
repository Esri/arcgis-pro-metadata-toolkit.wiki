ProGuide ArcGIS Pro Metadata Toolkit Installation

`Language:      C# and Visual Basic`
`Subject:       Framework`
`Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>`
`Organization:  Esri, http://www.esri.com`
`Date:          6/7/2018`
`ArcGIS Pro:    2.2`
`Visual Studio: 2015, 2017`

This ProGuide explains how to install and uninstall ArcGIS Pro Metadata Toolkit for .NET.

In this topic
Install ArcGIS Pro Metadata Toolkit for .NET
Uninstall ArcGIS Pro Metadata Toolkit for .NET

##Install ArcGIS Pro Metadata Toolkit for .NET
ArcGIS Pro Metadata Toolkit for .NET templates and utilities are available as Visual Studio extensions (.vsix files). You do not need administrative access or elevated user permissions to install ArcGIS Pro Metadata Toolkit for .NET.

To install ArcGIS Pro Metadata Toolkit for .NET, complete the following steps:

Start Visual Studio.
On the Tools menu, choose Extensions and Updates.
Search for ArcGIS Pro SDK for .NET:
Visual Studio 2015: Expand the Online folder on the left and choose Visual Studio Gallery.
Visual Studio 2017: Expand the Online folder on the left and choose Visual Studio Marketplace.
Online_Option1.png

Type ArcGIS Pro SDK in the search box in the upper right corner of the Extensions and Updates dialog box. Among the search results found, the items you'll need are ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) as shown in the following screen shot:

Search1.png

Choose the ArcGIS Pro SDK for .NET package and click the Download button.

The installation experience after this point varies slightly depending on if you are using Visual Studio 2015 or 2017. Follow the appropriate section for the IDE you are working with.

Visual Studio 2017: ArcGIS Pro SDK for .NET will be scheduled for install when Visual Studio 2017 windows are closed. Click Close to dismiss the Extensions and Update dialog and exit Visual Studio.

SDK_Install.png

The VSIX Installer dialog will appear. Click Modify to install ArcGIS Pro SDK for .NET. Proceed with the VSIX Install wizard to complete the installation.

SDK_Install.png

Visual Studio 2015: The Download and Install dialog box for ArcGIS Pro SDK for .NET appears. Click the Install button to complete the installation.

SDK_Install.png

To install ArcGIS Pro SDK for .NET (Utilities) from the Visual Studio Gallery or Marketplace, choose the ArcGIS Pro SDK for .NET (Utilities) package in the Extensions and Update dialog. Click the Download button. Install the ArcGIS Pro SDK for .NET (Utilities) package in the same manner explained above.

Verify that the ArcGIS Pro SDK for .NET templates and utilities are installed in Visual Studio. You should see an ArcGIS folder within the set of New Project templates for Visual C# and Visual Basic. ArcGIS_Pro_Addins_CS1.png

Note: After installation, the Extensions and Updates dialog box can be used to enable, disable, update, or uninstall the ArcGIS Pro SDK for .NET packages.

See ProGuide: Build your first add-in to learn how to create add-ins to customize and extend ArcGIS Pro.

Uninstall ArcGIS Pro SDK for .NET
Start Visual Studio.
On the Tools menu, choose Extensions and Updates.
Expand the Installed folder on the left and choose All.
Find the ArcGIS Pro SDK for .NET and ArcGIS Pro SDK for .NET (Utilities) packages and click the Uninstall button.
vsix-uninstall.png