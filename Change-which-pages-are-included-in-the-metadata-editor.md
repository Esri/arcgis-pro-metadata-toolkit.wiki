# Customizing a metadata style

There are several reasons to customize one of the metadata styles provided with ArcGIS. For example
- Use a different schema for validation.
- Use a different translator to export metadata.
- Use a custom XSLT stylesheet for display.
- Use a custom set of validation rules to evaluate content.
- Use a different set of pages to author content.

These are illustrated using examples below. In each case, a base metadata style configuration file should be copied and given a new name. Make the desired modifications to the new metadata style configuration file. 

## The Item Description metadata style

You can learn about configure a metadata style by looking at the configuration for the default Item Description metadata style. It is illustrated in the example provided below.

The Item Description metadata style's configuration has the following format:

```xml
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
```

This configuration defines a metadata style intended to describe items that will be shared using ArcGIS Online or Portal for ArcGIS, by organizations with no obligation or desire to create standard-compliant metadata. The Profile Name property has the value “ItemDescription”. 

Only the Item Description page is included in the metadata editor, within one Overview section. This style uses a brief metadata display that only shows the content that can be edited on the Item Description page. This display is accomplished using the brief metadata stylesheet, ArcGISPro.xsl.

Descriptions authored with this metadata style are not intended to conform to a metadata standard. However, the style is associated with the ISO 19139 metadata format in case a need arises to import or export metadata to a standard-compliant XML format. 

When items are published to ArcGIS Online, they must have a title, a brief summary, and at least one tag. Therefore, the Validate Pages property has the value “True”, and validation rules requiring this information have been provided for the MTK_ItemInfo page. If any of the required metadata elements are missing from the item’s metadata or if they are present but have no content, error messages will appear at the top of the page indicating that the information is required, and the controls used to provide that information will have a red background. 

## The FGDC CSDGM metadata style

In contrast, the FGDC CSDGM Metadata style has the following overall format. The validation rules are intentionally left out in the XML shown below because they are extensive.

```xml
<metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
  <transformStyle>FGDC</transformStyle>
  <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
  <editor>
    <forms>
      <section class="CustomMetadataEditor1.Sections.Overview">
        <page class="CustomMetadataEditor1.Pages.MTK_ItemInfo"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_Keywords"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_DatasetCitation"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ResourceCitationContacts"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ContactManager"></page>
      </section>
      <section class="CustomMetadataEditor1.Sections.Metadata">
        <page class="CustomMetadataEditor1.Pages.MTK_MetadataDetails"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_MetadataContacts"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_MetadataMaintenance"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_MetadataConstraints"></page>
      </section>
      <section class="CustomMetadataEditor1.Sections.Resource">
        <page class="CustomMetadataEditor1.Pages.MTK_ResourceDetails"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ResourceExtent"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ResourcePoc"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ResourceMaintenance"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ResourceConstraints"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_SpatialRepresentation"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_ContentInformation"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_DataQuality"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_LI_Lineage"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_DistributionInfo"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_EntityAttributeInfo"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_References"></page>
        <page class="CustomMetadataEditor1.Pages.MTK_GeoprocessingHistory"></page>
      </section>
    </forms>
  </editor>
</metadataConfig>
```

This metadata style is intended to author complete ArcGIS metadata content that conforms to the FGDC CSDGM standard, and to share that content outside of ArcGIS in the FGDC CSGDM XML format. The Profile Name property has the value “FGDC”. 

The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, details about the metadata itself, and detailed information about the item's data. Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGISProFull.xsl.

The FGDC CSDGM standard requires many metadata elements to be provided. In the version of the FGDC CSDGM Metadata style used by ArcGIS Pro, many validation rules have been defined to guide people through the process of creating CSDGM-compliant metadata content. Pro The Validate Pages property has the value “True” so the validation rules will appear in the ArcGIS metadata editor.

Suppose you generally want to follow the FGDC CSDGM guidelines, but you prefer to record a smaller amount of information than the standard requires, there are a couple different options.
- You can leave the pages in the metadata editor as they are, but change the rules that appear in the metadata editor to require less information. If you want to keep a page in the metadata editor, but no information on that page should be considered required, remove the entire validation group of elements. You can also delete individual rules from a page as appropriate. In this example, the Overview > Citation page validation rules have been modified to eliminate all rules pertaining to optional metadata content that may be provided; the change was made to a copy of the FGDC CSDGM Metadata.cfg file. 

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
