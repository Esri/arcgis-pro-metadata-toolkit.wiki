**In this topic**
* [Overview](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#overview)
* [Compile and test the custom metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Compile-and-test-the-custom-metadata-editor)
* [ArcGIS Pro Metadata Toolkit project](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#ArcGIS-Pro-Metadata-Toolkit-project)
* [Configuring a metadata style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style)
* [Customize the metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Customize-the-metadata-editor)

# Overview

The complete source code for the pages provided with the ArcGIS Pro metadata editor are included in this Visual Studio project template. 

While the code for the pages is the same as that provided in ArcGIS Pro, projects created from this template use a different namespace, and any pages you customize are compiled into an ArcGIS Pro Add-In (.esriAddinX file). This allows pages that you customize to be used in the ArcGIS Pro metadata editor alongside pages provided with ArcGIS Pro with no conflict. 

# Compile and test the custom metadata editor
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

* Properties—The string resources used on the metadata editor pages, and code lists used in the metadata editor's drop-down lists.
* References—Links between the project and the ArcGIS Pro dlls and resources that are installed on the computer.
* Icons—The graphic icons used in the editor that are not publicly available from ArcGIS Pro resources.
* Pages—The WPF user controls that define the forms for editing metadata.
* Sections—The groups of pages in the metadata editor's table of contents.
* Utils—The functions that are used by the editor to process metadata content.

The Config.daml file opens by default in Visual Studio. It defines both the add-in and the custom metadata style.  

The MetadataToolkitModule.cs file contains your add-in module code. The code will be similar to this:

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

Note that the module contains a private reference to your module instance, which is a singleton. The string CustomMetadataEditor1_Module is your module ID. Framework uses this ID to reference your module in the DAML file and to find your associated module instance in the FindModule method of the FrameworkApplication module. By default, your module class is called MetadataToolkitModule. The default namespace is the name you entered on the New Project dialog box, which in this case, is CustomMetadataEditor1.

Note also in the Config.daml file that the id attribute of the insertModule tag matches the ID within the MetadataToolkitModule.cs file and the className attribute also matches the class name of the module.

```xml
<modules>
    <insertModule id="CustomMetadataEditor1_Module" className="MetadataToolkitModule" autoLoad="false" caption="Metadata Toolkit Module">
```

**NOTE:** When an update is provided for ArcGIS Pro, the add-in that provides the custom metadata editor must be recompiled for the current version of ArcGIS Pro. 

Customizations should be made to the metadata style and the provided XAML pages and string resources as needed. It is not recommended to remove resources or XAML pages from the Visual Studio project that will not be customized. There are many dependencies between different pages, subpages, and resources. If a page is removed but later you want to add the page back to the project, it may be difficult to reestablish the dependencies properly.  

Provide your customizations to others by installing the add-in that was compiled. This adds the custom metadata editor as an option to ArcGIS Pro.

# Configuring a metadata style

A portion of the Config.daml file defines the component that is being inserted by the add-in. This includes the definition of the custom metadata style.

A metadata style determines how ArcGIS Pro displays, edits, transforms, and validates metadata content. Metadata styles installed with ArcGIS Pro and any metadata styles installed by an add-in created with the ArcGIS Pro Metadata Toolkit appear in the Metadata Styles drop-down list in the ArcGIS Pro Options dialog box on the Metadata tab.  

## The Item Description metadata style

You can learn about metadata styles by looking at the configuration for the ArcGIS Pro metadata editor's default Item Description metadata style. It is illustrated in the example provided below.

```xml
<categories>
  <updateCategory refID="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="ItemDescription" ValidatePages="True">
          <transformStyle>ISO19139</transformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISPro.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="CustomMetadataEditor1.Sections.Overview">		
                <page class="CustomMetadataEditor1.Pages.MTK_ItemInfo">
                  <validation>
                    <!-- title is required -->
                    <exists xpath="/metadata/dataIdInfo/idCitation/resTitle[. != '']" ref="resTitle"/>
            
                    <!-- summary (purpose) is required -->
                    <for xpath="/metadata[not(tool)]">
                      <exists xpath="dataIdInfo/idPurp[. != '']" ref="idPurp"/>  
                    </for>
            
                    <!-- at least one tag is required -->
                    <for xpath="/metadata/dataIdInfo/searchKeys">
                      <exists xpath="bag[. != '']" ref="searchKeys"/>   
                    </for> 
                  </validation>
                </page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </updateCategory>
</categories>
```

This configuration defines a metadata style intended to describe items that will be shared using ArcGIS Online or Portal for ArcGIS, by organizations with no obligation or desire to create standard-compliant metadata. The Profile Name property has the value “ItemDescription”. 

Only the Item Description page is included in the metadata editor, within one Overview section. This style uses a brief metadata display that only shows the content that can be edited on the Item Description page. This display is accomplished using the brief metadata stylesheet, ArcGISPro.xsl.

Descriptions authored with this metadata style are not intended to conform to a metadata standard. However, the style is associated with the ISO 19139 metadata format in case a need arises to import or export metadata to a standard-compliant XML format. 

When items are published to ArcGIS Online, they must have a title, a brief summary, and at least one tag. Therefore, the Validate Pages property has the value “True”, and validation rules requiring this information have been provided for the MTK_ItemInfo page. If any of the required metadata elements are missing from the item’s metadata or if they are present but have no content, error messages will appear at the top of the page indicating that the information is required, and the controls used to provide that information will have a red background. 

## Metadata style properties

A metadata style defines the following properties.

| Property | Optionality | Domain | XPath |
| ---- | ---- | ---- | ---- |
| [Display Name](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Display-Name) | Required | Text | content/@displayName |
| [Profile Name](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Profile-Name) | Required | ItemDescription, ISO19139, NAP, INSPIRE, or FGDC | content/metadataConfig/@ArcGISProfile |
| [Validate Page Content](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Validate-Page-Content)	| Optional | True or False | content/metadataConfig/@ValidatePages |
| [Transformation](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Transformation) | Optional | Profile Name or Absolute File Path | content/metadataConfig/transformStyle |
| [Validation Schema](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Validation-Schema) | Optional | Absolute File Path, or URL | content/metadataConfig/validationSchemaURL |
| [Validation Namespace](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Validation-Namespace) | Optional | URI | content/metadataConfig/validationNamespaceURI |
| [Display XSLT](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Display-XSLT) | Required | Relative File Path, Absolute File Path, or URL | content/metadataConfig/viewerXslt |
| [Editor table of contents sections](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Editor-table-of-contents-sections) | Required | Assembly-Qualified Name (AQN) | content/metadataConfig/editor/forms/section/@class |
| [Pages included in metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Pages-included-in-metadata-editor) | Required | Assembly Qualified Name (AQN) | content/metadataConfig/editor/forms/section/page/@class |
| [Page validation rules evaluated by the metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Page-validation-rules-evaluated-by-the-metadata-editor) | Optional | ArcGIS metadata editor validation rules | content/metadataConfig/editor/forms/section/page/validation/* |

### Display Name
Identifies the metadata style in the ArcGIS Pro Options dialog box. By default, metadata styles created from the metadata toolkit will have the name "{Project Name} Metadata Toolkit Editor". 

![Select Custom Metadata Style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/get_started_select_custom_style.png "Select Custom Metadata Style")

### Profile Name
Uniquely identifies the metadata standard or profile that is being adhered to by the metadata style. 

This name is recorded in the item’s metadata when it is edited with the ArcGIS metadata editor and changes are saved. Both translators and the metadata editor pages may handle content differently based on this value.

### Validate Page Content

Identifies if content will be validated by the ArcGIS metadata editor while it is being edited.

When the ValidatePages attribute is True, content is validated by the metadata editor according to the rules specified for each page in the metadata style. When the attribute is False or absent, content is not validated while you are editing metadata.

All metadata styles provided with ArcGIS Pro validate metadata content in a manner that is appropriate for that style.

### Transformation

Determines how metadata is transformed when metadata is imported from a metadata standard's XML format to the ArcGIS metadata format, and when metadata is exported from the ArcGIS metadata format to a metadata standard’s XML format.

For metadata styles installed with ArcGIS Pro, the value references a Profile Name value. Each Profile Name is associated with an import XSLT and an export XSLT that is installed with the software. The importers are installed in the <ArcGIS Pro Installation Location>\Resources\Metadata\Import folder. The exporters are installed in the <ArcGIS Pro Installation Location>\Resources\Metadata\Export folder.

### Validation Schema
_**NOTE:** Validating an item's metadata content using an XML Schema is not yet available in ArcGIS Pro. However, the properties that allow for this capability in the future are present in the metadata style._

Determines the schema that will be used to validate exported metadata using an XML Schema or an XML DTD.

ArcGIS metadata will be exported to a standard XML format; then the exported file will be validated using the XML schema identified by this value. Schemas are not provided with ArcGIS Pro. Use schemas provided by an appropriate standards organizations or metadata community. This value should provide a URL address or an absolute file path to locate the appropriate XSD or DTD.

### Validation Namespace
_**NOTE:** Validating an item's metadata content using an XML Schema is not yet available in ArcGIS Pro. However, the properties that allow for this capability in the future are present in the metadata style._

Identifies the XML namespace or element that will be validated by the schema provided in the Validation Schema property.

If Validation Schema identifies an XML Schema, specify the namespace that will be validated, if appropriate. Some XML Schemas require you to specify a namespace, while others do not. If Validation Schema identifies an XML DTD, specify the root element of the exported XML document that will be validated. If a value isn’t provided and a Validation Schema is specified, a default Namespace URI won’t be provided when the Validate Metadata tool is opened.

### Display XSLT

Determines the XSLT 1.0 stylesheet that will be used to display metadata in the Description tab.

An item’s metadata is made available to the ArcGIS metadata editor as an XML document. To display this information, an XSLT stylesheet generates an HTML page. The XSLT must operate in a manner that is consistent with Microsoft .NET Framework; a stylesheet that works in XML Spy or Firefox may not work in ArcGIS due to .NET Framework requirements, even if it can interpret the ArcGIS metadata format.

When a relative file path is provided, this value is appended to the <ArcGIS Installation Location>\Resources to locate a stylesheet that was installed by ArcGIS Pro. Two stylesheets are provided with ArcGIS Pro for display: ArcGISPro.xsl and ArcGISProFull.xsl. Alternatively provide a URL address or an absolute file path to locate the appropriate stylesheet.

If a value isn’t provided, the item’s metadata will be displayed using the ArcGISProFull.xsl stylesheet. If the provided XSLT stylesheet can’t be located, or it produces an error while generating the HTML page, an error message will indicate this problem.

### Editor table of contents sections

Determines how pages are grouped in the metadata editor’s table of contents and the label associated with the group.

When many pages are available, they can be grouped into sections in the table of contents. Organizing the pages can make it easier to identify the importance of a page and the content with which it is associated. At least one section must be present to contain the pages included in the editor. The Item Description metadata style has a section that includes one page.

### Pages included in metadata editor

Determines the pages that are available when editing metadata and the label that appears in the table of contents for a page.

Each page element identifies an XAML page that is included in the ArcGIS metadata editor and adds it to the table of contents. Pages are identified by Assembly Qualified Name (AQN). They appear in the table of contents in the same order in which they are provided in the configuration file.

All metadata styles should include the Item Description page. This page is required to support the ArcGIS platform. Updated metadata content is inserted into the associated map or layer files and the ArcGIS Pro search index. This page is identified by the AQN: CustomMetadataEditor1.Pages.MTK_ItemInfo.

If the page identified by the fully qualified name or its assembly can’t be found by the ArcGIS Pro metadata editor, there will be an empty entry in the editor’s table of contents. For example, this might occur if the assembly name or page name was spelled incorrectly.

### Page validation rules evaluated by the metadata editor

Determines the rules that will be used to evaluate the content that may be entered on that page.

If a page has a validation element that contains a set of rules, the ArcGIS Pro metadata editor will use those rules to evaluate the content associated with that page. If all rules pass, the page’s icon in the table of contents will have a green check mark. If any rule fails, the page’s icon will have a red X. The message associated with a failed rule appears at the top of the page.

If a page element does not contain a validation group element, no rules will be evaluated for this page. The page will always have a plain icon in the metadata editor’s table of contents.

# Customize the metadata editor

Customize the metadata style in the Config.daml file, the metadata editor pages, and the string resources as needed to support a custom profile, or organizational or community requirements for metadata. 

Learn how to:
- [Change which pages are included in the metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-which-pages-are-included-in-the-metadata-editor)
- [Create a new custom page](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Create-a-custom-metadata-editor-page)
- Customize the contents of a drop-down list on an existing page
- [Change how metadata is displayed](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display)
- [Customize the validation rules for a page](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-validation-rules-for-a-page)
- [Customize how metadata is imported and exported](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Create-a-custom-metadata-translator)

- Use a different schema for validation.
- Use a different translator to export metadata.
- Use a custom XSLT stylesheet for display.
- Use a custom set of validation rules to evaluate content.
- Use a different set of pages to author content.
