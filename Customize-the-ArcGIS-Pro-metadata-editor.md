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

1. Copy the contents CustomMetadataEditor Source folder for the appropriate version of Visual Studio to a suitable location.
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

# Configuring a metadata style

The settings defined in the metadata style determine how ArcGIS displays, edits, exports, and validates metadata. Set the appropriate metadata style using any ArcGIS for Desktop application. The styles provided with the software are installed at <ArcGIS Installation Location>\Metadata\Config. Files stored in this location with the file extension .cfg appear in the Metadata Styles drop-down list in the Desktop application’s Options dialog box on the Metadata tab.  

A metadata style is an XML configuration file that defines the following properties.

| Property | Optionality | Domain | XPath |
| ---- | ---- | ---- | ---- |
| Profile Name | Required | ItemDescription, ISO19139, NAP, INSPIRE, or FGDC | /metadataConfig/@ArcGISProfile |
| Validate Page Content	| Optional | True or False | /metadataConfig/@ValidatePages |
| Translator | Optional | Relative File Path | /metadataConfig/translator |
| Validation Schema | Optional | Absolute File Path, or URL | /metadataConfig/validationSchemaURL |
| Validation Namespace | Optional | URI | /metadataConfig/validationNamespaceURI |
| Display XSLT | Required | Relative File Path, Absolute File Path, or URL | /metadataConfig/viewerXslt |
| Editor table of contents visibility | Optional | True or False | /metadataConfig/editor/@hideSidebar |
| Editor table of contents sections | Required | Assembly-Qualified Name (AQN) | /metadataConfig/editor/forms/section/@class |
| Pages included in metadata editor | Required | Assembly Qualified Name (AQN) | /metadataConfig/editor/forms/section/page/@class |
| Page validation rules evaluated by the metadata editor | Optional | ArcGIS metadata editor validation rules | /metadataConfig/editor/forms/section/page/validation/* |

### Profile Name
Uniquely identifies the metadata standard or profile that is being adhered to by the metadata style. 

This name is recorded in the item’s metadata when it is edited with the ArcGIS metadata editor and changes are saved. Both translators and the metadata editor pages may handle content differently based on this value.

### Validate Page Content

Identifies if content will be validated by the ArcGIS metadata editor while it is being edited.

When the ValidatePages attribute is True, content is validated by the metadata editor according to the rules specified for each page. When the attribute is False or absent, content is not validated while you are editing metadata.

All metadata styles provided with ArcGIS for Desktop validate metadata content in a manner that is appropriate for that style.

### Translator

Determines how metadata is exported from the ArcGIS metadata format to a metadata standard’s XML format.

This value is appended to the ArcGIS for Desktop installation location to locate a Translator configuration file. The translators provided with ArcGIS for Desktop are installed in the <ArcGIS Installation Location>\Metadata\Translators folder.

This value is used to automatically populate the Translator parameter in the Export Metadata geoprocessing tool when you click the Export and Validate buttons in the Description tab, or when you click the Export Metadata and Validate Metadata buttons on the Metadata toolbar in ArcCatalog.

If a value isn’t provided, the Export button won’t appear in the Description tab. The Export Metadata button on the ArcCatalog Metadata toolbar will still be available; a default Translator won’t be provided when the Export Metadata tool is opened.

### Validation Schema

Determines the schema that will be used to validate exported metadata using .NET Framework’s XML parser. Either an XML Schema or an XML DTD can be used for validation.

ArcGIS metadata is exported to a standard XML format; then the exported file is validated using the XML schema identified by this value. Schemas are not provided with ArcGIS for Desktop to validate standard metadata XML formats. Metadata is intended to be validated using schemas provided by the standards organizations. This value should provide a URL address or an absolute file path to locate the appropriate XSD or DTD.

This value is used to automatically populate the Schema URL parameter in the Validate Metadata geoprocessing tool when you click the Validate button in the Description tab or the Validate Metadata button on the ArcCatalog Metadata toolbar. If a value isn’t provided, the Validate button won’t appear in the Description tab. However, the Validate Metadata button will still be available on the ArcCatalog Metadata toolbar—the Schema URL parameter will be empty when the Validate Metadata tool opens.

### Validation Namespace

Identifies the XML namespace or element that will be validated by the schema provided in the Validation Schema property.

If Validation Schema identifies an XML Schema, specify the namespace that will be validated, if appropriate. Some XML Schemas require you to specify a namespace, while others do not. If Validation Schema identifies an XML DTD, specify the root element of the exported XML document that will be validated.<br/>If a value isn’t provided and a Validation Schema is specified, a default Namespace URI won’t be provided when the Validate Metadata tool is opened.

### Display XSLT

Determines the XSLT 1.0 stylesheet that will be used to display metadata in the Description tab.

An item’s metadata is made available to the ArcGIS metadata editor as an XML document. To display this information, an XSLT stylesheet generates an HTML page. The XSLT must operate in a manner that is consistent with Microsoft .NET Framework; a stylesheet that works in XML Spy or Firefox may not work in ArcGIS due to .NET Framework requirements, even if it can interpret the ArcGIS metadata format.

This value is appended to the ArcGIS for Desktop installation location to locate a stylesheet. Two stylesheets are provided with ArcGIS for Desktop that can be used for display: ArcGIS.xsl and ArcGIS_ItemDesription.xsl. These files are installed in the <ArcGIS Installation Location>\Metadata\Stylesheets folder. Alternatively provide a URL address or an absolute file path to locate the appropriate stylesheet.

If a value isn’t provided, the item’s metadata will be displayed using the ArcGIS.xsl stylesheet. If the provided XSLT stylesheet can’t be located, or it produces an error while generating the HTML page, an error message will indicate this problem.

### Editor table of contents visibility

Determines if the metadata editor’s table of contents is visible.

When the hideSidebar attribute is True, the table of contents is hidden. The table of contents should be hidden only if the editor has a single page. This setting is used with the Item Description metadata style.

When the hideSidebar attribute is False or absent, the table of contents is displayed. When many pages are available, you must use the table of contents to access the available pages. This setting is used by all metadata styles except Item Description.

### Editor table of contents sections

Determines how pages are grouped in the metadata editor’s table of contents and the label associated with the group.

When many pages are available, they can be grouped into sections in the table of contents. Organizing the pages can make it easier to identify the importance of a page and the content with which it is associated. At least one section must be present to contain the pages included in the editor. The Item Description metadata style has a section that includes one page.

### Pages included in metadata editor

Determines the pages that are available when editing metadata and the label that appears in the table of contents for a page.

Each page element identifies an XAML page that is included in the ArcGIS metadata editor and adds it to the table of contents. Pages are identified by Assembly Qualified Name (AQN). They appear in the table of contents in the same order in which they are provided in the configuration file.

All metadata styles should include the Item Description page. This page is required to support ArcGIS software. Updated metadata content is inserted into the associated map or layer files and the ArcGIS for Desktop Search index. This page is identified by the AQN: ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo.

If the page identified by the fully qualified name or its assembly can’t be found by the ArcGIS metadata editor, there will be an empty entry in the editor’s table of contents. The page won’t load because it can’t be found. For example, this might occur if the assembly name or page name was spelled incorrectly.

### Page validation rules evaluated by the metadata editor

Determines the rules that will be used to evaluate the content that may be entered on that page.

If a page has a validation element that contains a set of rules, the ArcGIS metadata editor will use those rules to evaluate the content associated with that page. If all rules pass, the page’s icon in the table of contents will have a green check mark. If any rule fails, the page’s icon will have a red X. The message associated with a failed rule appears at the top of the page.

If a page element does not contain a validation group element, no rules will be evaluated for this page. The page will always have a plain icon in the metadata editor’s table of contents.

## The Item Description metadata style

You can learn about configure a metadata style by looking at the configuration for the default Item Description metadata style. It is illustrated in the example provided below.

The Item Description metadata style's configuration has the following format:

```xml
<metadataConfig ArcGISProfile="ItemDescription" ValidatePages="True">
  <translator></translator>
  <validationNamespaceURI></validationNamespaceURI>
  <validationSchemaURL></validationSchemaURL>
  <viewerXslt>Metadata\Stylesheets\ArcGIS_ItemDescription.xsl</viewerXslt>
  <editor hideSidebar="True">
    <forms>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Overview">		
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo">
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
```

This configuration defines a metadata style intended to describe items that will be shared using ArcGIS Online or Portal for ArcGIS, by organizations with no obligation or desire to create standard-compliant metadata. The Profile Name property has the value “ItemDescription”. 

Descriptions authored with this metadata style are not intended to conform to a metadata standard. Therefore, there is no reason to export the information to a standard-compliant XML format; the exported documents wouldn’t be valid according to any standard XML schema because they would be missing required information. Default values are not provided for the Translator, Validation Schema, and Validation Namespace properties; as a result, the Export and Validate buttons do not appear in the Description tab.

Because only one page is included in the editor, its table of contents is hidden. One section is present, which contains the Item Description page. Only the content that can be edited on the Item Description page is displayed using the brief metadata stylesheet, ArcGIS_ItemDescription.xsl.

When items are published to ArcGIS Online, they must have a title, a brief summary, and at least one tag. Therefore, the Validate Pages property has the value “True”, and validation rules requiring this information have been provided for the ItemInfo page. If any of the required metadata elements are missing from the item’s metadata or if they are present but have no content, error messages will appear at the top of the page indicating that the information is required, and the controls used to provide that information will have a red background. 

## The FGDC CSDGM metadata style

In contrast, the FGDC CSDGM Metadata.cfg file has the following overall format—the validation rules are intentionally left out in the XML shown below because they are extensive: 

```xml
<metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
  <translator>Metadata\Translator\ArcGIS2FGDC.xml</translator>
  <validationNamespaceURI>metadata</validationNamespaceURI>
  <validationSchemaURL>http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.dtd</validationSchemaURL>
  <viewerXslt>Metadata\Stylesheets\ArcGIS.xsl</viewerXslt>
  <editor>
    <forms>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Overview">
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.Keywords"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.DatasetCitation"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceCitationContacts"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ContactManager"></page>
      </section>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Metadata">
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataDetails"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataContacts"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataMaintenance"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataConstraints"></page>
      </section>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Resource">
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceDetails"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceExtent"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourcePoc"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceMaintenance"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceConstraints"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.SpatialRepresentation"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ContentInformation"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.DataQuality"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.LI_Lineage"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.DistributionInfo"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.EntityAttributeInfo"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.References"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.GeoprocessingHistory"></page>
      </section>
    </forms>
  </editor>
</metadataConfig>
```

This configuration defines a metadata style that is intended to be used to author complete ArcGIS metadata content that conforms to the FGDC CSDGM standard, and to share content outside of ArcGIS in the FGDC CSGDM XML format. The Profile Name property has the value “FGDC”. 

A default value is provided for the Translator property to export metadata content to an FGDC CSDGM-formatted XML file using the ArcGIS to FGDC translator provided with ArcGIS for Desktop. Default values are provided for the Validation Schema and Validation Namespace properties to validate the exported FGDC CSDGM-formatted XML file using the online FGDC CSDGM metadata DTD. 

The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, details about the metadata itself, and detailed information about the item. The editor’s table of contents will be visible because the hideSidebar attribute is not included. Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGIS.xsl.

The FGDC CSDGM standard requires many metadata elements to be provided. In the version of the FGDC CSDGM Metadata style used by ArcGIS for Desktop, many validation rules have been defined to guide people through the process of creating CSDGM-compliant metadata content. Each page element contains the rules that are appropriate to the metadata content managed by that page; you can see these rules if you look at the FGDC CSDGM Metadata.cfg file in an XML editor. The Validate Pages property has the value “True” so the validation rules will appear in the ArcGIS metadata editor.
