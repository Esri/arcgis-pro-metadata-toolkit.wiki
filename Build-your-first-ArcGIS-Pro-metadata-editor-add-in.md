# Overview

The complete source code for the pages provided with the ArcGIS Pro metadata editor are included in this Visual Studio project template. 

While the code for the pages is the same as that provided in ArcGIS Pro, projects created from this template use a different namespace, and any pages you customize are compiled into an ArcGIS Pro Add-In (.esriAddinX file). This allows pages that you customize to be used in the ArcGIS Pro metadata editor alongside pages provided with ArcGIS Pro with no conflict. 

## Compile and test the custom metadata editor
The following steps are required to build and test the toolkit’s custom metadata editor.

1. In Visual Studio, click the **File** menu and click **New > Project**.
    - ![New Project](https://camo.githubusercontent.com/77a060c71c274e3a7114dce64858dc615c369c37/68747470733a2f2f657372692e6769746875622e696f2f6172636769732d70726f2d73646b2f696d616765732f436f6d6d6f6e2f4e657750726f6a6563742e706e67 "New Project")
2. In the **New Project** dialog box, click **Installed > Visual C# > ArcGIS** on the left.
3. Click ArcGIS Pro Metadata Toolkit in the list.
    - ![New Metadata Toolkit Project](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/raw/gh-pages/images/verify_toolkit_installed.png "New Metadata Toolkit Project")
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
![Select Custom Metadata Style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/get_started_select_custom_style.png "Select Custom Metadata Style")
12. Click OK.
13. Click the **Back** button at the top of the menu to return to the project.
14. Click the **View** menu on the ribbon, and click **Catalog View** in the **Windows** group.
15. Click Databases in the **Contents** pane, then click the project's default geodatabase in the catalog view's contents list.
16. On the catalog view's tab on the ribbon in the **Metadata** group, click **Edit**.
    - All pages included in the ArcGIS Pro Metadata Toolkit are present in the editor. This includes copies of the metadata editor pages provided with ArcGIS Pro but which are derived from your custom metadata editor project instead of the installed version of ArcGIS Pro. A sample Custom Page is also included in the Overview group of pages.
    - ![Custom Pages Loaded](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/get_started_pages_loaded.png "Custom Pages Loaded")
17. Make some edits to the item's metadata on the **Item Description** page in the metadata editor.
18. Click **Save** on the **Metadata** tab on the ribbon to save your changes.
19. Close the metadata editor view to stop editing the item's metadata.
20. If the Details panel is not open in the catalog view, click the **Show/Hide Details Panel** button in the top right corner to open it.
    - You can see the changes you saved to the item's metadata.
21. Stop debugging in Visual Studio.

If you browse into the Visual Studio project's bin folder for that was created when the project was compiled, you can see an ArcGIS Pro Add-In was created.

# ArcGIS Pro Metadata Toolkit project

The Visual C# project has the following content:

![New Toolkit Project Content](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/get_started_solution_explorer.png "New Toolkit Project Content")

A ArcGIS Pro Metadata Toolkit project includes the following folders:
* Properties—The string resources and code lists used in the editor
* Icons—The graphic icons used in the editor
* Pages—The WPF user controls that define the forms for editing metadata
* Sections—The groups of pages in the metadata editor's table of contents
* Utils—The functions that are used to process metadata content

The Config.daml file opens by default in Visual Studio. It defines both the add-in and the custom metadata style.  

The MetadataToolkitModule1.cs file contains your add-in module code. The code will be similar to this:

```cs
namespace CustomMetadataEditor1 {

  internal class MetadataToolkitModule : Module {

    private static MetadataToolkitModule _this = null;

    /// <summary>
    /// Retrieve the singleton instance to this module here
    /// </summary>

    public static MetadataToolkitModule Current {
      get {
        return _this ?? (_this = (MetadataToolkitModule)FrameworkApplication.FindModule("CustomMetadataEditor1_Module"));
      }
    }
  }
}
```

Note that the module contains a private reference to your module instance, which is a singleton. The string ProAppModule_Module is your module ID. Framework uses this ID to reference your module in the DAML file and to find your associated module instance in the FindModule method of the FrameworkApplication module. By default, your module class is called Module1. The default namespace is the name you entered on the New Project dialog box, which in this case, is ProAppModule.

Note also in the Config.daml file that the id attribute of the insertModule tag matches the ID within the Module1.cs file and the className attribute also matches the class name of the module.

```
<modules>
    <insertModule id="ProAppModule_Module" className="Module1" autoLoad="false" caption="Module1">
```

The default namespace CustomMetadataEditor and default build target CustomMetadataEditor.dll are used; these should be changed to more appropriate names before any customizations are distributed. 


6. Copy the Custom Metadata Editor All Pages.cfg metadata style configuration file from the ArcGIS Metadata Toolkit 10.6\Examples\custom metadata styles folder to the <ArcGIS Installation Location>\Metadata\Config folder.

7. The Custom Metadata Editor All Pages.cfg metadata style uses the XML.xsl stylesheet provided with this toolkit for display. Copy this custom stylesheet from the ArcGIS Metadata Toolkit 10.6\Examples\custom display folder to <ArcGIS Installation Location>\Metadata\Stylesheets.

16. Provide a new name for the custom editor that will appear in the ArcGIS Pro Options dialog box

17. Reference sample files provided with the toolkit in the configuration (add these into the project as resources?)
* <ArcGIS Installation Location>\Metadata\Stylesheets—custom metadata XSLT stylesheet for display
* <ArcGIS Installation Location>\Metadata\Translator—custom translator configuration file for exporting metadata
* <ArcGIS Installation Location>\Metadata\Translator\Transforms—custom XSLT transformations for importing or exporting metadata

**NOTE:** When an update is provided for ArcGIS Pro, the add-in that provides the custom metadata editor must be recompiled against the new version of the _ESRI.ArcGIS.MetadataEditor.dll_. 


Customizations should be made to the provided XAML pages and string resources as needed. 

It is not recommended to remove XAML pages from the Visual Studio project that will not be customized. There are many dependencies between different pages, subpages, and resources. If a page is removed but later you want to add the page back to the project, it may be difficult to reestablish the dependencies properly.  

Custom metadata editor pages should be accompanied by a custom metadata style configuration file that deploys those pages. When creating this custom metadata style, any pages included in the custom style that were not customized should be derived from the ArcGIS metadata editor assembly provided with ArcGIS for Desktop rather than the custom metadata editor assembly. This way, anyone using the custom style will be able to take advantage of fixes or enhancements to those pages that may be provided with ArcGIS for Desktop Service Packs.

Customizations should be provided by installing the add-in that was compiled. This adds the custom metadata editor as an option to ArcGIS Pro.

