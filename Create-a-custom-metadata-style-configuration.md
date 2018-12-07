# Customizing a metadata style

There are several reasons to customize one of the metadata styles provided with ArcGIS. For example
- Use a different schema for validation.
- Use a different translator to export metadata.
- Use a custom XSLT stylesheet for display.
- Use a custom set of validation rules to evaluate content.
- Use a different set of pages to author content.

These are illustrated using examples below. In each case, a base metadata style configuration file should be copied and given a new name. Make the desired modifications to the new metadata style configuration file. 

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

Suppose you wanted to use the same FGDC metadata style provided with ArcGIS, illustrated above, but you wanted to validate the metadata using a different XML schema instead of the online CSDGM XML DTD. To do so, you would create a copy of the provided FGDC CSDGM Metadata.cfg file and name it Custom FGDC CSDGM Metadata Schema.cfg, for example. Change the Validation Schema property to identify the location of the XML schema to use instead, and change the Validation Namespace property appropriately for that schema.

For example, if you wanted to use the online CSDGM XML Schema, you would set the Validation Schema property to “http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.xsd” and set the Validation Namespace property so it does not have a value. If your organization has a custom XML Schema that you use, you can provide the appropriate internal location from which it can be accessed, either as a URL or as a UNC path. In the same manner, if you are following the ISO metadata standards and you prefer to use a different set of ISO XML Schemas for validation instead, you might change the Validation Schema URL currently used by the ISO-based metadata styles. Please be aware that only some of the ISO metadata schemas that are available from the OGC site will successfully validate ISO 19119 content describing services. 

If your metadata was created following a custom set of rules, you may want this fact to be reflected in any XML files that are exported from ArcGIS. To do so, you would create a copy of the XSLT used to export metadata and modify it to produce an output XML file in a manner appropriate for your metadata standard or profile. Then create a custom Translator XML file that references the XSLT for exporting metadata. 

An example of a custom Translator is provided with this toolkit that exports FGDC CSDGM metadata in the same manner as the exporter provided with ArcGIS for Desktop, except the values recorded in the Metadata Standard Name and Metadata Standard Version elements will be “Custom FGDC Metadata Rules” and “2011”, respectively. A reference to a custom metadata profile document is also included in the exported XML file. To use this example translator, copy the XSLT file ArcGIS2FGDCcustom.xsl to the <ArcGIS Installation Location>\Metadata\Translator\Transforms folder and copy the translator XML file ARCGIS2FGDCcustom.xml to the <ArcGIS Installation Location>\Metadata\Translator folder. Then change the Translator property in the new metadata style configuration file to “Metadata\Translator\ARCGIS2FGDCcustom.xml”.

Similarly, you might want to use one of the metadata styles provided with ArcGIS for Desktop, but you have a custom XSLT 1.0 stylesheet that you would prefer to use to display the metadata. For example, an XML.xsl stylesheet is provided with this toolkit that allows you to see the XML format in which the metadata is made available to the ArcGIS metadata editor. This view can be very useful at times. To use the provided XML stylesheet for display, copy the ISO 19139 Metadata Implementation Specification.cfg file and name the copy XML ISO 19139 Metadata Implementation Specification.cfg, for example. Copy the provided XML.xsl file to the <ArcGIS Installation Location>\Metadata\Stylesheets folder. Then change the Display XSLT property in the new metadata style configuration file to “Metadata\Stylesheets\XML.xsl”. 

Suppose you generally want to follow the FGDC CSDGM guidelines, but you prefer to record a smaller amount of information than it requires. You can leave the pages in the metadata editor as they are, but change the rules that appear in the metadata editor to require less information. If you want to keep a page in the metadata editor, but no information on that page should be considered required, remove the entire validation group of elements. You can also delete individual rules from a page as appropriate. In this example, the Overview > Citation page validation rules have been modified to eliminate all rules pertaining to optional metadata content that may be provided; the change was made to a copy of the FGDC CSDGM Metadata.cfg file. 

```xml
<page class="ESRI.ArcGIS.Metadata.Editor.Pages.DatasetCitation">
  <validation>
    <for xpath="//dataIdInfo/idCitation[resTitle | date]">

      <!-- title is required -->
      <exists xpath="resTitle[. != '']" ref="resTitle"/>

      <!-- publication date is required -->
      <exists xpath="date/pubDate[. != '']" ref="pubDate"/>

    </for>            
  </validation>
</page>
```

Adding custom validation rules is discussed in Customizing the validation rules for a page. 

## Customizing the ISO 19139 metadata style for core elements, INSPIRE, and NAP

If you want to use the ISO 19139 Metadata Implementation Specification.cfg metadata style provided with ArcGIS, but you prefer to maintain only the core set of information recommended by ISO 19115, you can create a version of the provided metadata style configuration that includes fewer pages. To do this, copy the ISO 19139 Metadata Implementation Specification.cfg file and name it ISO 19139 Core Metadata Implementation Specification.cfg. In the new metadata style configuration file, limit the page entries in each section as follows. Mandatory, conditional, and optional core elements are indicated by (M), (C), and (O), respectively.

Overview
- Item Description—ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo
    - Abstract describing the dataset (M)
    - Dataset title (M)
- Topics & Keywords—ESRI.ArcGIS.Metadata.Editor.Pages.Keywords
    - Dataset topic category (M)
- Citation—ESRI.ArcGIS.Metadata.Editor.Pages.DatasetCitation
    - Dataset title (M)
    - Dataset reference date (M)

Metadata
- Details—ESRI.ArcGIS.Metadata.Editor.Pages.MetadataDetails
    - Metadata date stamp (M)
    - Metadata language (C)
    - Metadata file identifier (O)
    - Metadata character set (C)
        - The metadata character set is always UTF-8 when metadata is created, upgraded, or processed in ArcGIS; therefore, the appropriate character set code is always added by ArcGIS software.
- Contacts—ESRI.ArcGIS.Metadata.Editor.Pages.MetadataContacts
    - Metadata point of contact (M)

Resource
- Details—ESRI.ArcGIS.Metadata.Editor.Pages.ResourceDetails
    - Dataset language (M)
    - Dataset character set (C) 
        - The dataset character set is set by default to UTF-8, which is generally appropriate for current data created with ArcGIS. However, this may not be appropriate for the data format that is being used, the RDBMS code page, or the version of ArcGIS that was used to initially create the data. You may need to modify this value.
    - Spatial resolution of the dataset (O)
    - Spatial representation type (O)
- Extent—ESRI.ArcGIS.Metadata.Editor.Pages.ResourceExtent
    - Geographic location of the dataset (by four coordinates or by geographic identifier) (C)
    - Additional extent information for the dataset (vertical and temporal) (O)
- Points of Contact—ESRI.ArcGIS.Metadata.Editor.Pages.ResourcePoc
    - Dataset responsible party (O)
- Spatial Reference—ESRI.ArcGIS.Metadata.Editor.Pages.ReferenceSystem
    - Reference system (O)
- Lineage—ESRI.ArcGIS.Metadata.Editor.Pages.LI_Lineage
    - Lineage (O)
- Distribution—ESRI.ArcGIS.Metadata.Editor.Pages.DistributionInfo
    - Distribution format (O)

The ISO core elements Metadata standard name (O) and Metadata standard version (O) are always added automatically when metadata is exported to the ISO 19139 XML format based on the Profile Name property in the metadata style configuration file. These elements are not available in the editor. If they were included in the editor and contained manually provided content, and you later change the metadata style used by ArcGIS, those values would no longer be appropriate.

If you want to include geoprocessing operations in the resource’s lineage, you might also include the Geoprocessing History page—ESRI.ArcGIS.Metadata.Editor.Pages.GeoprocessingHistory. 

If you were interested in documenting services following ISO 19119, you might also want to include the Service Details page—ESRI.ArcGIS.Metadata.Editor.Pages.Services. 

The modified configuration file, without any validation rules, would look like this:

```xml
<metadataConfig ArcGISProfile="ISO19139">
  <translator>Metadata\Translator\ESRI_ISO2ISO19139.xml</translator>
  <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
  <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
  <viewerXslt>Metadata\Stylesheets\ArcGIS.xsl</viewerXslt>
  <editor>
    <forms>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Overview">		
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo"></page>		
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.Keywords"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.DatasetCitation"></page>
      </section>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Metadata">
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataDetails"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.MetadataContacts"></page>
      </section>
      <section class="ESRI.ArcGIS.Metadata.Editor.Sections.Resource">		
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceDetails"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.Services"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourceExtent"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ResourcePoc"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ReferenceSystem"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.LI_Lineage"></page>
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.DistributionInfo"></page>		
        <page class="ESRI.ArcGIS.Metadata.Editor.Pages.GeoprocessingHistory"></page>
      </section>			
    </forms>
  </editor>
</metadataConfig>
```

If you are using the North American Profile or INSPIRE metadata styles, you should also include the Locales—ESRI.ArcGIS.Metadata.Editor.Pages.Locales—page if you plan to provide any information about the item in another language using the ArcGIS metadata editor. 

For the INSPIRE metadata style, the following pages must be included in the Resource section to provide content required by the INSPIRE Metadata Directive:

Resource
- Constraints—ESRI.ArcGIS.Metadata.Editor.Pages.ResourceConstraints
    - Limitation of public access information (M)
- Quality—ESRI.ArcGIS.Metadata.Editor.Pages.DataQuality
    - Conformity with the INSPIRE specification description (M)

The INSPIRE Metadata Directive indicates that Conformity with the INSPIRE specification description should be indicated by providing a data quality report of the type Domain Consistency that identifies the specification that was followed.

## Including custom pages

If you create a custom page for the ArcGIS metadata editor, you must also create a custom metadata style that loads the custom page into the editor. Any libraries containing custom pages should be distributed along with a custom metadata style so a person can immediately use the custom pages. Copy the appropriate metadata style and add your custom page to it.

If your custom page does not have any validation rules, it can be added to the appropriate section using the following format. A metadata style may include pages from several different custom libraries.

```xml
<page class="[Namespace].[Page class name],[Assembly name]"></page>
```

The namespace, page class name, and assembly name are all case-sensitive. Examples of building custom pages and adding them to a custom metadata style are provided later in this document.

If you don’t want to build the samples from scratch, some example Visual Studio projects and custom metadata styles are provided. Open and build the Custom Pages project and copy the resulting CustomPages.dll to the <ArcGIS Installation Location>\bin folder. Copy the custom CustomPages.cfg metadata style to the <ArcGIS Installation Location>\Metadata\Config folder. Copy the custom XML.xsl stylesheet to the <ArcGIS Installation Location>\Metadata\Stylesheets folder. 

After adding a custom metadata style to the <ArcGIS Installation Location>\Metadata\Config folder, the next time the Options dialog box is opened for an ArcGIS for Desktop application, the new style will appear in the Metadata Style list. When you click Apply or OK, the Windows registry is updated to reference the appropriate metadata style configuration file at HKEY_CURRENT_USER\Software\ESRI\Desktop10.6\Metadata\Config. The CurrConfig value is set to the name of the configuration file without the .cfg file extension. The metadata style identified in the registry will be consulted when any ArcGIS for Desktop application accesses and manages an item’s metadata to determine which settings to use. 

If you select the Custom Pages metadata style, the metadata display shows the metadata’s XML structure. If you edit an item’s metadata, a custom Tracking Info page appears in the ArcGIS metadata editor’s table of contents following the Item Description page. After saving your changes, you can see the custom metadata elements added by the custom page in the item’s metadata content.

Tip: If the Description tab is being used when you change the metadata style, click another tab and click the Description tab again to reload the ArcGIS metadata editor in the Description tab with all of the new metadata style’s settings. 
