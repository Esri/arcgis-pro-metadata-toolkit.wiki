# Overview

The complete source code for the pages provided with the ArcGIS Pro metadata editor are included in this Visual Studio project template. 

While the code for the pages is the same as that provided in ArcGIS Pro, projects created from this template use a different namespace, and any pages you customize are compiled into an ArcGIS Pro Add-In (.esriAddinX file). This allows pages that you customize to be used in the ArcGIS Pro metadata editor alongside pages provided with ArcGIS Pro with no conflict. 

## Compile and test the custom metadata editor without changes
The following steps are required to build and test the toolkit’s custom metadata editor.

1. In Visual Studio, click the **File** menu and click **New > Project**.
2. In the **New Project** dialog box, click **Installed > Visual C# > ArcGIS** on the left.
3. Click ArcGIS Pro Metadata Toolkit in the list.
4. At the bottom of the New Project dialog box, provide a name for the project such as CustomMetadataEditor1, and a location such as C:\test\ProCustomMetadataEditor.
5. Click OK.
    - A new project is created that contains all of the metadata editor pages included with the toolkit as well as a new blank custom page.
6. Build this project.
7. Run the project by clicking the **Start** button.
    - ArcGIS Pro will start.
8. Open any project.
9. Click the **Project** tab on the ribbon and click **Options**.
10. In the **Options** dialog box, click the **Metadata** tab.
11. Click the **Metadata style** drop-down list and click the metadata style for your custom metadata editor, e.g. CustomMetadataEditor1 Metadata Toolkit Editor.
12. Click OK.
13. Click the Back button at the top of the menu to return to the project.
14. Click the **View** menu on the ribbon, and click **Catalog View** in the **Windows** group.
15. Click Databases in the **Contents** pane, then click the project's default geodatabase in the catalog view's contents list.
16. On the catalog view's tab on the ribbon in the **Metadata** group, click **Edit**.
    - All pages included in the ArcGIS Pro Metadata Toolkit are present in the editor. This includes copies of the metadata editor pages provided with ArcGIS Pro but which are derived from your custom metadata editor project instead of the installed version of ArcGIS Pro. A sample Custom Page is also included in the Overview group of pages.
17. Make some edits to the item's metadata on the Item Description page in the metadata editor.
18. Click Save on the Metadata tab on the ribbon to save your changes.
19. Close the metadata editor view to stop editing the item's metadata.
20. If the Details panel is not open in the catalog view, click the Show/Hide Details Panel button in the top right corner to open it.
    - You can see the changes you saved to the item's metadata.
21. Stop debugging in Visual Studio.

If you browse into the Visual Studio project's bin folder for that was created when the project was compiled, you can see an ArcGIS Pro Add-In was created.

# More stuff

The default namespace CustomMetadataEditor and default build target CustomMetadataEditor.dll are used; these should be changed to more appropriate names before any customizations are distributed. 

The CustomMetadataEditor project uses the following set of folders:
* Icons—The graphic icons used throughout the editor
* Pages—The WPF user controls that define the forms for editing metadata
* Properties—The string resources and code lists used in the editor
* Themes—The location of generic.xaml containing all the visual styles used in the project


6. Copy the Custom Metadata Editor All Pages.cfg metadata style configuration file from the ArcGIS Metadata Toolkit 10.6\Examples\custom metadata styles folder to the <ArcGIS Installation Location>\Metadata\Config folder.
7. The Custom Metadata Editor All Pages.cfg metadata style uses the XML.xsl stylesheet provided with this toolkit for display. Copy this custom stylesheet from the ArcGIS Metadata Toolkit 10.6\Examples\custom display folder to <ArcGIS Installation Location>\Metadata\Stylesheets.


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

