Many agencies have a requirement to follow a geospatial metadata content standard such as _ISO 19115:2003 - Geographic information -- Metadata_, or the _Content Standard for Digital Geospatial Metadata_ (CSDGM) that was created by the U.S. Federal Geospatial Data Committee (FGDC). However, sometimes and organization's internal requirements don't exactly match the standard's specification. 

For example, an organization may choose to present a metadata editor that is more limited in scope to focus efforts and improve the likelihood of fully completing a document that includes the most important information. To that end, you may want to take one of the metadata styles provided with ArcGIS Pro and reduce the number of pages included in the metadata editor, and/or the number of controls presented on a page. This is illustrated in the following examples.

**In this topic:**
- [Author minimum mandatory FGDC CSDGM metadata content](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-pages-used-in-the-metadata-editor#Author-minimum-mandatory-FGDC-CSDGM-metadata-content)
- [Author ISO 19115 content using core metadata concepts](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-pages-used-in-the-metadata-editor#Author-ISO-19115-content-using-core-metadata-concepts)

## Author minimum mandatory FGDC CSDGM metadata content

The FGDC CSDGM Metadata style that is installed with ArcGIS Pro has the following overall format. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="esri_metadata_metadataEditor_fgdc" className="FGDCMetadataEditor">
      <content type="FGDC" id="FGDC CSDGM Metadata" displayName="FGDC CSDGM Metadata">
        <metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
          <validationNamespaceURI>metadata</validationNamespaceURI>
          <validationSchemaURL>http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.dtd</validationSchemaURL>
          <tranformStyle>FGDC</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataConstraints"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourcePoc"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.SpatialRepresentation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ContentInformation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DataQuality"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.LI_Lineage"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DistributionInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.EntityAttributeInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.References"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.GeoprocessingHistory"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

This metadata style is intended to author complete ArcGIS metadata content that conforms to the FGDC CSDGM metadata standard. Here is a quick look at the properties described in [Configuring a metadata style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style):
- When content is shared outside of the ArcGIS platform in the FGDC CSGDM XML format, or when metadata is imported from the FGDC CSDGM XML format to an ArcGIS item, the installed translators for this style are referenced using the transformStyle keyword “FGDC”.
- Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGISProFull.xsl.
- Because the Validate Pages property has the value “True”, validation rules defined for each page are used to validate metadata content as you type.
- No validation rules are present for any page in the example above. They were intentionally left out because they are extensive. These are discussed in another topic.
- The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, details about the metadata itself, and detailed information about the item's data. 

If you want to author metadata that includes only the minimum mandatory set of FGDC CSDGM metadata content, you can do so by removing pages from the configuration file that do not include minimum mandatory content. Here is a quick look at which pages in the metadata editor include CSDGM elements that are either mandatory or conditional. These are indicated in the list below by (M) and (C), respectively. The name of the page that appears in the ArcGIS metadata editor is provided along with the identifier for the page that is used in the configuration file.

**Overview**
- Item Description (ItemInfo)
    - Title (M)
    - Abstract (M)
    - Purpose (M)
    - Use Constraints (M)
    - Bounding Coordinates (M)
    - Tags (C)
        - a tag, a topic category, or a keyword is required; any of these that are provided will be exported to the CSDGM format as a theme keyword
- Topics & Keywords (Keywords)
    - Topic category (C)
        - a tag, a topic category, or a keyword is required; any of these that are provided will be exported to the CSDGM format as a theme keyword
    - Theme Keywords (C)
- Citation (DatasetCitation)
    - Title (M)
    - Publication Date (M)
- Citation Contacts (ResourceCitationContacts)
    - Originator (M)
- Contact Manager (ContactManager)
        - used to save contact information that is used often so it can be easily loaded into the item's metadata when needed

**Metadata**
- Details (MetadataDetails)
    - Metadata Date (M)
- Contacts (MetadataContacts)
    - Metadata Contact (M)

**Resource**
- Details (ResourceDetails)
    - Progress (M)
- Extent (ResourceExtent)
    - Currentness Reference (M)
    - Time Period Information (M)
    - Bounding Coordinates (M)
- Maintenance (ResourceMaintenance)
    - Maintenance and Update Frequency (M)
- Constraints (ResourceConstraints)
    - Access Constraints (M)
    - Use Constraints (M)
- Distribution (DistributionInfo)
    - Online Linkage (C)
        - although not strictly required according to the CSDGM rules, this information is usually required when completed metadata is published, for example, to the data.gov site

To include only metadata editor pages that let you provide mandatory or conditional content as specified above, update the FGDC CSDGM Metadata style's Config.daml file by removing references to pages that are not included in the above list, as illustrated below. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
          <validationNamespaceURI>metadata</validationNamespaceURI>
          <validationSchemaURL>http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.dtd</validationSchemaURL>
          <tranformStyle>FGDC</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataContacts"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DistributionInfo"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

In this case, the Config.daml file defines a custom metadata editor add-in, but it references the sections and pages in the metadata editor that are included with ArcGIS Pro instead of the equivalent sections and pages that are included in the metadata toolkit. To reference the sections and pages included in the metadata toolkit, update the class references as illustrated below.

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
          <validationNamespaceURI>metadata</validationNamespaceURI>
          <validationSchemaURL>http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.dtd</validationSchemaURL>
          <tranformStyle>FGDC</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="CustomMetadataEditor1.Sections.Overview">
                <page class="CustomMetadataEditor1.Pages.ItemInfo"></page>
                <page class="CustomMetadataEditor1.Pages.Keywords"></page>
                <page class="CustomMetadataEditor1.Pages.DatasetCitation"></page>
                <page class="CustomMetadataEditor1.Pages.ResourceCitationContacts"></page>
                <page class="CustomMetadataEditor1.Pages.ContactManager"></page>
              </section>
              <section class="CustomMetadataEditor1.Sections.Metadata">
                <page class="CustomMetadataEditor1.Pages.MetadataDetails"></page>
                <page class="CustomMetadataEditor1.Pages.MetadataContacts"></page>
              </section>
              <section class="CustomMetadataEditor1.Sections.Resource">
                <page class="CustomMetadataEditor1.Pages.ResourceDetails"></page>
                <page class="CustomMetadataEditor1.Pages.ResourceExtent"></page>
                <page class="CustomMetadataEditor1.Pages.ResourceMaintenance"></page>
                <page class="CustomMetadataEditor1.Pages.ResourceConstraints"></page>
                <page class="CustomMetadataEditor1.Pages.DistributionInfo"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

## Author ISO 19115 content using core metadata concepts

The ISO 19139 Metadata Implementation Specification metadata style that is installed with ArcGIS Pro has the following overall format. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="esri_metadata_metadataEditor_iso19139Gml32" className="ISO19139Gml32MetadataEditor">
      <content type="ISO19139GML32" id="ISO 19139 Metadata Implementation Specification GML3.2" displayName="ISO 19139 Metadata Implementation Specification GML3.2">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
            <validationSchemaURL>http://standards.iso.org/ittf/PubliclyAvailableStandards/ISO_19139_Schemas/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformXslt>ArcGIS_2ISO19139gml321.xslt</tranformXslt>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.MetadataConstraints"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourcePoc"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.SpatialRepresentation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.ContentInformation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DataQuality"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.LI_Lineage"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.DistributionInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.EntityAttributeInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.References"></page>
                <page class="ArcGIS.Desktop.Metadata.Editor.Pages.GeoprocessingHistory"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

If you want to use the ISO 19139 Metadata Implementation Specification metadata style provided with ArcGIS Pro, but you prefer to maintain only the core set of information recommended by ISO 19115, you can create a version of the provided metadata style configuration that includes fewer pages. Mandatory, conditional, and optional core elements are indicated by (M), (C), and (O), respectively.

**Overview**
- Item Description (MTK_ItemInfo)
    - Abstract describing the dataset (M)
    - Dataset title (M)
- Topics & Keywords (MTK_Keywords)
    - Dataset topic category (M)
- Citation (MTK_DatasetCitation)
    - Dataset title (M)
    - Dataset reference date (M)

**Metadata**
- Details (MTK_MetadataDetails)
    - Metadata date stamp (M)
    - Metadata language (C)
    - Metadata file identifier (O)
    - Metadata character set (C)
        - The metadata character set is always UTF-8 when metadata is created, upgraded, or processed in ArcGIS; therefore, the appropriate character set code is always added by ArcGIS software.
- Contacts (MTK_MetadataContacts)
    - Metadata point of contact (M)

**Resource**
- Details (MTK_ResourceDetails)
    - Dataset language (M)
    - Dataset character set (C) 
        - The dataset character set is set by default to UTF-8, which is generally appropriate for current data created with ArcGIS. However, this may not be appropriate for the data format that is being used, the RDBMS code page, or the version of ArcGIS that was used to initially create the data. You may need to modify this value.
    - Spatial resolution of the dataset (O)
    - Spatial representation type (O)
- Extent (MTK_ResourceExtent)
    - Geographic location of the dataset (by four coordinates or by geographic identifier) (C)
    - Additional extent information for the dataset (vertical and temporal) (O)
- Points of Contact (MTK_ResourcePoc)
    - Dataset responsible party (O)
- Spatial Reference (MTK_ReferenceSystem)
    - Reference system (O)
- Lineage (MTK_LI_Lineage)
    - Lineage (O)
- Distribution (MTK_DistributionInfo)
    - Distribution format (O)

The ISO core elements Metadata standard name (O) and Metadata standard version (O) are always added automatically when metadata is exported to the ISO 19139 XML format based on the Profile Name property in the metadata style configuration file. These elements are not available in the editor. If they were included in the editor and contained manually provided content, and you later change the metadata style used by ArcGIS, those values would no longer be appropriate.

If you want to include geoprocessing operations in the resource’s lineage, you might also include the Geoprocessing History page—ESRI.ArcGIS.Metadata.Editor.Pages.GeoprocessingHistory. 

To include only metadata editor pages that let you provide mandatory or conditional content as specified above, update the the ISO 19139 Metadata Implementation Specification style's Config.daml file by removing references to pages that are not included in the above list, as illustrated below.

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


