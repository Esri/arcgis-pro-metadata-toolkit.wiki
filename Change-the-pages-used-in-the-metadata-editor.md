Many agencies have a requirement to follow a geospatial metadata content standard such as _ISO 19115:2003 - Geographic information -- Metadata_, or the _Content Standard for Digital Geospatial Metadata_ (CSDGM) that was created by the U.S. Federal Geospatial Data Committee (FGDC). However, sometimes an organization's internal requirements don't exactly match the standard's specification. 

For example, an organization may choose to present a metadata editor that is more limited in scope to focus efforts and improve the likelihood of fully completing a document that includes the most important information. To that end, you may want to take one of the metadata styles provided with ArcGIS Pro and reduce the number of pages included in the metadata editor, and/or the number of controls presented on a page. This is illustrated in the following examples.

**In this topic:**
- [Author minimum mandatory FGDC CSDGM metadata content](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Change-the-pages-used-in-the-metadata-editor#Author-minimum-mandatory-FGDC-CSDGM-metadata-content)
- [Author ISO 19115 content using core metadata concepts](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Change-the-pages-used-in-the-metadata-editor#Author-ISO-19115-content-using-core-metadata-concepts)
- [Default metadata style configurations](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Change-the-pages-used-in-the-metadata-editor#Default-metadata-style-configurations)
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
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataConstraints"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourcePoc"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.SpatialRepresentation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContentInformation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DataQuality"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.LI_Lineage"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.EntityAttributeInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.References"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.GeoprocessingHistory"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

This metadata style is intended to author complete ArcGIS metadata content that conforms to the FGDC CSDGM metadata standard. Here is a quick look at the properties described in [Configuring a metadata style](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style):
- When content is shared outside of the ArcGIS platform in the FGDC CSGDM XML format, or when metadata is imported from the FGDC CSDGM XML format to an ArcGIS item, the installed translators for this style are referenced using the transformStyle keyword “FGDC”.
- Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGISProFull.xsl.
- Because the Validate Pages property has the value “True”, validation rules defined for each page are used to validate metadata content as you type. No validation rules are shown for pages in the example above. They were intentionally left out because they are extensive. These are discussed in another topic.
- The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, information about the metadata itself, and detailed information about the item's data. 

If you want to author metadata that includes only the minimum mandatory set of FGDC CSDGM metadata content, you can do so by removing pages from the configuration file that do not include minimum mandatory content. Here is a quick look at which pages in the metadata editor include CSDGM elements that are either mandatory or conditional. These are indicated in the list below by (M) and (C), respectively. The name of the page that appears in the ArcGIS metadata editor is provided along with the class name for that page.

**Overview**
- Item Description (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo)
    - Title (M)
    - Abstract (M)
    - Purpose (M)
    - Use Constraints (M)
    - Bounding Coordinates (M)
    - Tags (C)
        - a tag, a topic category, or a keyword is required; any of these that are provided will be exported to the CSDGM format as a theme keyword
- Topics & Keywords (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords)
    - Topic category (C)
        - a tag, a topic category, or a keyword is required; any of these that are provided will be exported to the CSDGM format as a theme keyword
    - Theme Keywords (C)
- Citation (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation)
    - Title (M)
    - Publication Date (M)
- Citation Contacts (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceCitationContacts)
    - Originator (M)
- Contact Manager (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContactManager)
        - used to save contact information that is used often so it can be easily loaded when needed

**Metadata**
- Details (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails)
    - Metadata Date (M)
- Contacts (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts)
    - Metadata Contact (M)

**Resource**
- Details (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails)
    - Progress (M)
- Extent (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent)
    - Currentness Reference (M)
    - Time Period Information (M)
    - Bounding Coordinates (M)
- Maintenance (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceMaintenance)
    - Maintenance and Update Frequency (M)
- Constraints (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceConstraints)
    - Access Constraints (M)
    - Use Constraints (M)
- Distribution (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo)
    - Online Linkage (C)
        - although not strictly required according to the CSDGM rules, this information is usually required when completed metadata is published, for example, to the data.gov site

The mandatory elements Metadata Standard Name and Metadata Standard Version do not appear in the metadata editor. While metadata is maintained in the ArcGIS platform it is always stored in the ArcGIS Metadata format. When metadata is exported to the FGDC CSDGM format, that required element is added automatically to the exported metadata as part of that process. If these elements were included in the metadata editor and contained text typed by different people, the output value would not be consistent. Also, if you later change the metadata style used by ArcGIS Pro, those typed values would no longer be appropriate.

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
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

In this case, the Config.daml file defines a custom metadata editor add-in, but it references the sections and pages in the metadata editor that are included with ArcGIS Pro instead of the equivalent sections and pages that are included in the metadata toolkit. 

To reference the sections and pages included in the metadata toolkit, update the class references as illustrated below. Replace CustomMetadataEditor1 with the namespace you are using in your project. The sections and pages provided in the metadata toolkit are copies of the sections and pages installed with ArcGIS Pro, but they use a different namespace and have different identifiers so they can coexist in the metadata editor in ArcGIS Pro.

```xml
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
    </section>
    <section class="CustomMetadataEditor1.Sections.Resource">
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceDetails"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceExtent"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceMaintenance"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceConstraints"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_DistributionInfo"></page>
    </section>
   </forms>
</editor>
```

## Author ISO 19115 content using core metadata concepts

The ISO 19139 Metadata Implementation Specification metadata style that is installed with ArcGIS Pro has the following overall format. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="esri_metadata_metadataEditor_iso19139" className="ISO19139MetadataEditor">
      <content type="ISO19139" id="ISO 19139 Metadata Implementation Specification" displayName="ISO 19139 Metadata Implementation Specification">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
          <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformStyle>ISO19139</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Overview">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceCitationContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContactManager"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataConstraints"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Resource">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourcePoc"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceMaintenance"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceConstraints"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.SpatialRepresentation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ContentInformation"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DataQuality"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.LI_Lineage"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.EntityAttributeInfo"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.References"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.GeoprocessingHistory"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

This metadata style is intended to author complete ArcGIS metadata content that conforms to the ISO 19115 and ISO 19139 metadata standards. Here is a quick look at the properties described in [Configuring a metadata style](https://github.com/Esri/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style):
- When content is shared outside of the ArcGIS platform in the ISO 19139 XML format, or when metadata is imported from the ISO 19139 XML format to an ArcGIS item, the installed translators for this style are referenced by the string “ISO19139”.
- Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGISProFull.xsl.
- Because the Validate Pages property has the value “True”, validation rules defined for each page are used to validate metadata content as you type. No validation rules are present for any page in the example above. They were intentionally left out because they are extensive. These are discussed in another topic.
- The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, details about the metadata itself, and detailed information about the item's data. 

If you want to use the ISO 19139 Metadata Implementation Specification metadata style provided with ArcGIS Pro, but you prefer to maintain only the core set of metadata content that was originally recommended by ISO 19115, you can create a version of the provided metadata style configuration that includes fewer pages. Here is a look at which pages in the metadata editor include ISO 19115 core metadata elements. The name of the page that appears in the ArcGIS metadata editor is provided along with the class name for that page. Mandatory, conditional, and optional core elements are indicated by (M), (C), and (O), respectively.

**Overview**
- Item Description (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo)
    - Abstract describing the dataset (M)
    - Dataset title (M)
- Topics & Keywords (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords)
    - Dataset topic category (M)
- Citation (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation)
    - Dataset title (M)
    - Dataset reference date (M)

**Metadata**
- Details (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails)
    - Metadata date stamp (M)
    - Metadata language (C)
    - Metadata file identifier (O)
    - Metadata character set (C)
        - The metadata character set is always UTF-8 when metadata is created, upgraded, or processed in ArcGIS; therefore, the appropriate character set code is always added by ArcGIS software.
- Contacts (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts)
    - Metadata point of contact (M)

**Resource**
- Details (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails)
    - Dataset language (M)
    - Dataset character set (C) 
        - The dataset character set is set by default to UTF-8, which is generally appropriate for current data created with ArcGIS. However, this may not be appropriate for the data format that is being used, the RDBMS code page, or the version of ArcGIS that was used to initially create the data. You may need to modify this value.
    - Spatial resolution of the dataset (O)
    - Spatial representation type (O)
- Extent (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent)
    - Geographic location of the dataset (by four coordinates or by geographic identifier) (C)
    - Additional extent information for the dataset (vertical and temporal) (O)
- Points of Contact (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourcePoc)
    - Dataset responsible party (O)
- Spatial Reference (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ReferenceSystem)
    - Reference system (O)
- Lineage (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.LI_Lineage)
    - Lineage (O)
- Distribution (ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo)
    - Distribution format (O)

The optional ISO core elements Metadata Standard Name and Metadata Standard Version do not appear in the metadata editor. While metadata is maintained in the ArcGIS platform it is always stored in the ArcGIS Metadata format. When metadata is exported to the ISO 19139 format, these elements are added automatically to the exported metadata as part of that process. If these elements were included in the metadata editor and contained text typed by different people, the output value would not be consistent. Also, if you later change the metadata style used by ArcGIS Pro, those typed values would no longer be appropriate.

To include only metadata editor pages that let you provide core metadata content as specified above, update the the Config.daml in the metadata toolkit by referencing only the installed metadata editor pages that are included in the above list, as illustrated below.

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
          <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformStyle>ISO19139</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Overview">		
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ItemInfo"></page>		
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Keywords"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DatasetCitation"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Metadata">
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.MetadataContacts"></page>
              </section>
              <section class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Sections.Resource">		
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceDetails"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.Services"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourceExtent"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ResourcePoc"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.ReferenceSystem"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.LI_Lineage"></page>
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.DistributionInfo"></page>		
                <page class="ArcGIS.Desktop.Metadata.Editors.ClassicEditor.Pages.GeoprocessingHistory"></page>
              </section>			
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

In this case, the Config.daml file defines a custom metadata editor add-in, but it references the sections and pages in the metadata editor that are included with ArcGIS Pro instead of the equivalent sections and pages that are included in the metadata toolkit.

To reference the sections and pages included in the metadata toolkit, update the class references as illustrated below. Replace CustomMetadataEditor1 with the namespace you are using in your project. The sections and pages provided in the metadata toolkit are copies of the sections and pages installed with ArcGIS Pro, but they use a different namespace and have different identifiers so they can coexist in the metadata editor in ArcGIS Pro.

```xml
<editor>
  <forms>
    <section class="CustomMetadataEditor1.Sections.MTK_Overview">		
      <page class="CustomMetadataEditor1.Pages.MTK_ItemInfo"></page>		
      <page class="CustomMetadataEditor1.Pages.MTK_Keywords"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_DatasetCitation"></page>
    </section>
    <section class="CustomMetadataEditor1.Sections.MTK_Metadata">
      <page class="CustomMetadataEditor1.Pages.MTK_MetadataDetails"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_MetadataContacts"></page>
    </section>
    <section class="CustomMetadataEditor1.Sections.MTK_Resource">		
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceDetails"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_Services"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ResourceExtent"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ResourcePoc"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_ReferenceSystem"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_LI_Lineage"></page>
      <page class="CustomMetadataEditor1.Pages.MTK_DistributionInfo"></page>		
    </section>			
  </forms>
</editor>
```

## Default metadata style configurations

Copies of the metadata style configurations that are installed with ArcGIS Pro are provided as [resources in this repository](https://github.com/Esri/arcgis-pro-metadata-toolkit/tree/master/resources/default%20editor%20configurations). 
