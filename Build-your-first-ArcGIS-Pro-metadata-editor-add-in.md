# Overview

The complete source code for the pages provided with the ArcGIS Pro metadata editor are included in this Visual Studio project template. 

While the code for the pages is the same as that provided in ArcGIS Pro, projects created from this template use a different namespace, and any pages you customize are compiled into a separate assembly. This allows pages that you customize to be used in the ArcGIS Pro metadata editor alongside pages provided with ArcGIS Pro with no conflict. 

The default namespace CustomMetadataEditor and default build target CustomMetadataEditor.dll are used; these should be changed to more appropriate names before any customizations are distributed. 

The CustomMetadataEditor project uses the following set of folders:
* Icons—The graphic icons used throughout the editor
* Pages—The WPF user controls that define the forms for editing metadata
* Properties—The string resources and code lists used in the editor
* Themes—The location of generic.xaml containing all the visual styles used in the project

## Compile and test the custom metadata editor without changes
The following steps are required to build and test the toolkit’s custom metadata pages.

1. In Visual Studio, click the **File** menu and click **New > Project**.
2. In the **New Project** dialog box, click **Installed > Visual C# > ArcGIS** on the left.
3. Click ArcGIS Pro Metadata Toolkit in the list.
4. At the bottom of the New Project dialog box, provide a name for the project such as CustomMetadataEditor1, and a location such as C:\test\ProCustomMetadataEditor.
5. Click OK.
    - A new project is created that contains all of the metadata editor pages included with the toolkit as well as a new blank custom page.
6. Build this project.

2. Open the CustomMetadataEditor solution in Visual Studio.
3. Examine the project’s references in the Solution Explorer window. Add references to the files listed below by clicking the Project > Add Reference menu option. Use the Browse tab to browse to and select these files in the <ArcGIS Installation Location>\bin folder. As each reference is added, the warning symbol for that file will disappear in the Solution Explorer window.

    * ESRI.ArcGIS.ItemIndex.dll
    * ESRI.ArcGIS.MetadataEditor.dll
    * ESRI.ArcGIS.SearchCore.dll
    * WPFToolkit.dll

    If you have trouble adding a reference to the project, remove the existing broken reference and add the reference again.

4. Build the CustomMetadataEditor project. This creates a new CustomMetadataEditor.dll in the project’s bin folder.
5. Copy the CustomMetadataEditor.dll to the <ArcGIS Installation Location>\bin folder.
6. Copy the Custom Metadata Editor All Pages.cfg metadata style configuration file from the ArcGIS Metadata Toolkit 10.6\Examples\custom metadata styles folder to the <ArcGIS Installation Location>\Metadata\Config folder.
7. The Custom Metadata Editor All Pages.cfg metadata style uses the XML.xsl stylesheet provided with this toolkit for display. Copy this custom stylesheet from the ArcGIS Metadata Toolkit 10.6\Examples\custom display folder to <ArcGIS Installation Location>\Metadata\Stylesheets.
8. Start an ArcGIS for Desktop application such as ArcCatalog.
9. Open the application’s Options dialog box, for example, by clicking Customize > ArcCatalog Options.
10. Click the Metadata tab.
11. Choose the Custom Metadata Editor All Pages style in the drop-down list.
12. Click OK.
13. If the Description tab is active, click another tab and click the Description tab again to reload the ArcGIS metadata editor based on the new configuration.
14. View an item’s metadata in the Description Tab.
15. Click Edit. All pages provided with ArcGIS are present in the editor; the pages provided with ArcGIS for Desktop are replaced by the equivalent pages derived from the CustomMetadataEditor.dll.
16. _NEED TO ADD STEPS TO COVER CREATING THE CUSTOM METADATA EDITOR CONFIGURATION REPLACING THE FOLLOWING STEPS FROM BEFORE_ Provide a new name for the custom editor that will appear in the ArcGIS Pro Options dialog box
17. Reference sample files provided with the toolkit in the configuration (add these into the project as resources?)
* <ArcGIS Installation Location>\Metadata\Stylesheets—custom metadata XSLT stylesheet for display
* <ArcGIS Installation Location>\Metadata\Translator—custom translator configuration file for exporting metadata
* <ArcGIS Installation Location>\Metadata\Translator\Transforms—custom XSLT transformations for importing or exporting metadata

**NOTE:** When an update is provided for ArcGIS Pro, the add-in that provides the custom metadata editor must be recompiled against the new version of the _ESRI.ArcGIS.MetadataEditor.dll_. 


This document does not intend to provide a complete tutorial for modifying the pages in the ArcGIS metadata editor or detailed XAML programming instructions. 

Customizations should be made to the provided XAML pages and string resources as needed. 

It is not recommended to remove XAML pages from the Visual Studio project that will not be customized. There are many dependencies between different pages, subpages, and resources. If a page is removed but later you want to add the page back to the project, it may be difficult to reestablish the dependencies properly.  

Custom metadata editor pages should be accompanied by a custom metadata style configuration file that deploys those pages. When creating this custom metadata style, any pages included in the custom style that were not customized should be derived from the ArcGIS metadata editor assembly provided with ArcGIS for Desktop rather than the custom metadata editor assembly. This way, anyone using the custom style will be able to take advantage of fixes or enhancements to those pages that may be provided with ArcGIS for Desktop Service Packs.

Customizations should be provided by installing the add-in that was compiled. This adds the custom metadata editor as an option to ArcGIS Pro.

