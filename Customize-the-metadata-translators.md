Adding custom values to metadata for items used within your organization is sufficient if you have no requirement to share that metadata with others. Sometimes the custom values added are required when you share metadata for items within a specific community. 

When your metadata contains custom elements or values, you must update the metadata display because the XSLT stylesheets used by ArcGIS Pro to display metadata don't know about the custom elements or values. Similarly, the XSLT stylesheets used by ArcGIS Pro to import and export metadata don't know about the custom elements or values and must also be updated. Otherwise, the custom content will not be included in the metadata you share with your community.

**In this topic:**
- [Understanding the ArcGIS Pro XSLT translators](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-translators#Understanding-the-ArcGIS-Pro-XSLT-translators)
- [Use different stylesheets to translate metadata](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-translators#Use-different-stylesheets-to-translate-metadata)
- [Customize a metadata exporter](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-translators#Customize-a-metadata-exporter)
- [Customize a metadata importer](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-translators#Customize-a-metadata-importer)

## Understanding the ArcGIS Pro XSLT translators 

As discussed for [customizing the metadata display](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display), when metadata is transformed from another XML format to the ArcGIS metadata format (importing), or from the ArcGIS metadata format to another XML format (exporting) these processes can only be accomplished using XSLT 1.0 stylesheets. The Microsoft .NET Framework only supports the 1.0 version of the XSLT standard. The stylesheets that are used by ArcGIS Pro to transform metadata are installed at ProInstallLocation\Resources\Metadata\Import and ProInstallLocation\Resources\Metadata\Export.

If you look at the ISO19139_2ArcGIS.xslt stylesheet in an XML editing application, you can see several of the variables defined at the top of the file require content defined in the codes.xml file that is stored adjacent to the XSLT files. When updating an importer or exporter to support your custom values, it is important that you start with a copy of the correct translator for your workflow, and that you copy all of the files you need to import and export metadata.  

| XSLT File | Explanation |
| ---- | ---- |
| Export/ArcGIS_2FgdcCsdgm.xslt | Exports metadata content stored in the ArcGIS metadata format to the FGDC CSDGM XML format. Used by default with the FGDC CSDGM Metadata style. |
| Export/ArcGIS_2ISO19139.xslt | Exports metadata content stored in the ArcGIS metadata format to the ISO 19139 XML format. Used by default with the ISO 19139 Metadata Implementation Specification, INSPIRE Metadata Directive, and North American Profile of ISO19115 2003 styles. |
| Export/ArcGIS_2ISO19139gml32.xslt | Exports metadata content stored in the ArcGIS metadata format to the ISO 19139 XML format with the GML 3.2.1 namespace. Used by default with the ISO 19139 Metadata Implementation Specification and Item Description styles. |
| Import/codes.xml | Defines the two-letter and three-letter country codes and language codes defined in the ISO 3166 and ISO 632 standards. Referenced by the FgdcCsdgm_2ArcGIS.xslt, ISO19139_2ArcGIS.xslt, and ISO19139gml32_2ArcGIS.xslt stylesheets. |
| Import/EsriIso_2ArcGIS.xslt | Upgrades metadata content stored in the ESRI-ISO metadata format (which was used in versions of ArcGIS for Desktop that are currently unsupported) to the ArcGIS metadata format. Considered when you use the "Discover the type for me" option. |
| Import/FgdcCsdgm_2ArcGIS.xslt | Imports metadata content stored in the FGDC CSDGM XML format to the ArcGIS metadata format. Used by default with the FGDC CSDGM Metadata style. |
| Import/ISO19139_2ArcGIS.xslt | Places metadata content stored in the ArcGIS metadata format on the page in a specific order. Used by default with the ISO 19139 Metadata Implementation Specification, INSPIRE Metadata Directive, and North American Profile of ISO19115 2003 styles. |
| Import/ISO19139gml32_2ArcGIS.xslt | Places metadata content stored in the ArcGIS metadata format on the page in a specific order. Used by default with the ISO 19139 Metadata Implementation Specification style. |

As discussed in [Configuring a metadata style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style), the metadata styles provided with ArcGIS Pro are associated with the appropriate set of translators for import and export using a simple reference such as "ISO19139" or "FGDC". This allows a certain flexibility for the ArcGIS Pro metadata editor to consider an XML file that is being imported, and use the correct version of a transformation instead of having the operation fail because a namespace in the imported file doesn't match incorrect. If you don't need to customize the translators, you can reference the appropriate group of translators using the same keywords.

## Use different stylesheets to translate metadata

After updating the Content page in the metadata editor to include a custom codelist value, the metadata importers and exporters will not be able to process the custom value and the exported metadata element will be empty. However, you can update the XSLT stylesheets that are used to import and export metadata to handle the custom value when it is present. Similarly, you can update those translators to handle the custom metadata elements added using the custom metadata editor page.

1. Copy the following files from the ProInstallationLocation\Resources\Metadata\Import folder to another location to which you have write access such as C:\test: codes.xml and ISO19139_2ArcGIS.xslt. Rename the XSLT file ISO19139_2ArcGIScustom.xslt.
2. Copy the ArcGIS_2ISO19139.xslt files from the ProInstallationLocation\Resources\Metadata\Export folder to the same location. Rename the file ArcGIS_2ISO19139custom.xslt.
3. You can specify the XSLT stylesheets that are used to import and export metadata by updating the transformStyle property in the Config.daml file. 

    For example, open the Visual Studio project created when you [built your first metadata editor add-in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). Update the Config.daml file to remove the ISO19139 reference in the transformStyle property add the importStyle and exportStyle properties in its place. Record the path to the custom import and export XSLT stylesheets in the new properties. This change is illustrated in the example below. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
          <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformStyle>
              <importStyle>C:\test\ISO19139_2ArcGIScustom.xslt</importStyle>
              <exportStyle>C:\test\ArcGIS_2ISO19139custom.xslt</exportStyle>
          </tranformStyle>
          <viewerXslt>Metadata\Stylesheets\XML.XSL</viewerXslt>
          <editor>
            ...
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

Build the CustomMetadataEditor1 project as described in [Build your first ArcGIS metadata editor add in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). An .esriAddinX file is created and automatically added to ArcGIS Pro.

If you haven't selected the custom metadata editor's metadata style yet in ArcGIS Pro, start the application and click Settings on the Start Page. Click Options, and click the Metadata tab in the Options dialog box. Click the custom metadata style in the drop-down list, for example, CustomMetadataEditor1 Metadata Toolkit Editor, then click OK. 

After this change, when you click Import in the Metadata group on the Catalog tab on the ribbon, your custom metadata importer becomes available as an option in the "Type of metadata to import" drop-down list. 

![Custom importer](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/custom_translator_import.png "Custom importer")

Also, when you click Export in the Metadata group on the Catalog tab on the ribbon, your custom metadata exporter becomes available as an option in the "Type of metadata to export" drop-down list. These changes take effect immediately.

![Custom exporter](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/custom_translator_export.png "Custom exporter")

## Customize a metadata exporter

After [updating the Content page in the metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-values-in-a-list#Update-the-metadata-editor-page) to include a custom codelist value, the ISO 19139 metadata exporter will incorrectly represent the value as being derived from the ISO 19115 metadata standard. However, you can update the XSLT stylesheets that are used to export an item's metadata content to a different XML format to give the custom value the correct attribution.

Also, suppose the values added on the [custom metadata editor page](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Create-a-custom-page) were associated with a community profile, and the profile defined a place for that content in an XML document that is based on the ISO 19139 XML metadata format. 

The steps below will walk you through both types of changes.

1. Open the ArcGIS_2ISO19139custom.xslt file from your C:\test folder in Visual Studio or another application that can be used to edit XML documents.
2. Locate the template that associates the Content Type codes stored in the metadata with a substitute value that is included in the exported metadata document to represent this value.

```xml
<xsl:template name="contentTypCode">
  <xsl:choose>
    <xsl:when test=". = '001'">
      <xsl:text>image</xsl:text>
    </xsl:when>
    <xsl:when test=". = '002'">
      <xsl:text>thematicClassification</xsl:text>
    </xsl:when>
    <xsl:when test=". = '003'">
      <xsl:text>physicalMeasurement</xsl:text>
    </xsl:when>
  </xsl:choose>
</xsl:template>
```

3. Add two additional xsl:when statements to cover the additional custom values that may be added to an item's metadata. If the custom values aren't recognized by this template, the content type value will not be exported.

```xml
<xsl:template name="contentTypCode">
  <xsl:choose>
    <xsl:when test=". = '001'">
      <xsl:text>image</xsl:text>
    </xsl:when>
    <xsl:when test=". = '002'">
      <xsl:text>thematicClassification</xsl:text>
    </xsl:when>
    <xsl:when test=". = '003'">
      <xsl:text>physicalMeasurement</xsl:text>
    </xsl:when>
    <xsl:when test=". = '101'">
      <xsl:text>predictedSurface</xsl:text>
    </xsl:when>
    <xsl:when test=". = '102'">
      <xsl:text>heatMap</xsl:text>
    </xsl:when>
  </xsl:choose>
</xsl:template>
```

4. Locate the XSLT template that determines how the codes associated with the MD_CoverageContentTypeCode codelist are exported. The bulk of the work is accomplished with the following statement. The namespaces that are required on the output metadata elements are not shown here to improve readability.

```xml
<xsl:when test="count (contentTyp/ContentTypCd/@value[. != '']) &gt; 1">
  <xsl:for-each select="(contentTyp/ContentTypCd/@value[. != ''])[1]">
    <xsl:variable name="code">
      <xsl:call-template name="contentTypCode"/>
    </xsl:variable>
    <xsl:variable name="codelistID">http://www.isotc211.org/2005/resources/Codelist/gmxCodelists.xml#MD_CoverageContentTypeCode</xsl:variable>
    <xsl:variable name="codespace">ISOTC211/19115</xsl:variable>
    <xsl:if test="($code != '')">
      <contentType ...>
        <MD_CoverageContentTypeCode codeList="{$codelistID}" codeListValue="{$code}" codeSpace="{$codespace}">
          <xsl:value-of select="$code"/>
        </MD_CoverageContentTypeCode>
      </contentType>
    </xsl:if>
  </xsl:for-each>
</xsl:when>
```

This template assumes that each coded value associated with the Content Type element is derived from the ISO 19115 metadata standard. When the two additional custom values that are associated with various ArcGIS raster outputs are exported, they should instead be associated with Esri identifiers.

The coded value stored in the metadata is placed into the code variable. The other variables are set to always represent specific values associated with the ISO 19115 metadata standard. 

The xsl:if statement determines that if the metadata element isn't empty, the output will contain the coded value, and the specified identifiers associated with that value. Options must be added to set the identifier variables appropriately for the standard and custom coded values. 

3. Add an xsl:choose statement within the codelistID xsl:variable declaration. Move the current URL that is always specified into the xsl:otherwise statement. Include a test for the xsl:when statement that checks to see if the code provided is greater than 100, and if so specify the URL http://arcgis.com instead.

```xml
<xsl:variable name="codelistID">
  <xsl:choose>
    <xsl:when test="(. &gt; 100)">http://arcgis.com</xsl:when>
    <xsl:otherwise>http://www.isotc211.org/2005/resources/Codelist/gmxCodelists.xml#MD_CoverageContentTypeCode</xsl:otherwise>
  </xsl:choose>
</xsl:variable>
```

4. Repeat the above process for the codespace xsl:variable declaration. Add an xsl:choose statement within to assign the text "ArcGIS" as the codespace if the code provided is greater than 100, and move the current text that is always specified into the xsl:otherwise statement. 

```xml
<xsl:variable name="codelistID">
  <xsl:choose>
    <xsl:when test="(. &gt; 100)">ArcGIS</xsl:when>
    <xsl:otherwise>ISOTC211/19115</xsl:otherwise>
  </xsl:choose>
</xsl:variable>
```

5. Next, locate the place in the exporter where any value the ArcGIS metadata element idStatus is handled during export. Following its xsl:for-each statement, add a new xsl:for-each statement that handles the custom tracking information content, if it is present. Within that, add a separate xsl:for-each statement that selects and handles each of the custom tracking elements, if they are present and have content.

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

6. For the trackingStatus element, place its value into a variable. Use an xsl:if statement to ensure a value is present. If so, add elements to the XML output that contain this value. 

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus>
        <COM_CertStatusCode>
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

The output XML elements must be associated with all of the namespaces as determined by the ISO 19139 metadata implementation specification's requirements. These namespace declarations must be made on the certificationStatus element, but were omitted in the code shown above for readability. If the namespace declarations are omitted on output elements, the XSLT transformation will not complete successfully. They need to be specified as follows:

```xml
<certificationStatus xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
```

7. In ISO 19139 metadata, coded values are expected to have a codespace that indicates the origin of the coded value specification, as well as the codelist's identifier. These custom values represent a custom codelist that might be included in a community profile. Add codespace, codeList, and codeListValue attributes to the output elements. The codespace and codeList attributes should provide suitable references for the community profile that is being followed. 

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus>
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="{$code}" codeSpace="CommunityStandard">
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

The final result for the trackingStatus element is represented below:

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="{$code}" codeSpace="CommunityStandard">
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

8. Add similar handling for the trackingPosition element. Since this custom element is a text string, place its content into a gco:CharacterString element as specified by the ISO 19139 metadata implementation specification.  

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    ...
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
    <certificationGroup>
      <gco:CharacterString>
        <xsl:value-of select="."/>
      </gco:CharacterString>
    </certificationGroup>
  </xsl:for-each>
</xsl:for-each>
```

With the required output namespaces are added to the output elements, the final result for the trackingPosition element is represented below:

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    ...
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
        <certificationGroup xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
          <gco:CharacterString>
            <xsl:value-of select="."/>
          </gco:CharacterString>
        </certificationGroup>
  </xsl:for-each>
</xsl:for-each>
```

9. Save the changes to the ArcGIS_2ISO19139custom.xslt file and close it.
10. Ensure you are using the CustomMetadataEditor1 Metadata Toolkit Editor metadata style in ArcGIS Pro.
11. Open a project, and in the Catalog view, browse to and select an item with metadata content that was added by the custom metadata editor pages. 
12. On the Catalog tab on the ribbon, in the Metadata group, click Export. Click the Type of metadata to export drop-down list and click CustomMetadataEditor1 Metadata Toolkit Editor.
13. In the Export metadata to text box, type the path and file name of the output XML file that will be created, e.g. "C:\test\itemMetadata_export.xml", and click OK.
14. In Windows Explorer, browse to the output location and open the output XML file in Visual Studio or another application that can be used to edit XML documents. The XML file includes the following content

```xml
<MD_Metadata xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  ...
  <identificationInfo>
    <MD_DataIdentification>
      ...
      <certificationStatus>
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="reviewed" codeSpace="CommunityStandard">reviewed</COM_CertStatusCode>
      </certificationStatus>
      <certificationGroup>
        <gco:CharacterString>Dept. 200</gco:CharacterString>
      </certificationGroup>
      ...
    </MD_DataIdentification>
  </identificationInfo>
  <contentInfo>
    <MD_CoverageDescription>
      <attributeDescription>
        <gco:RecordType>estimate</gco:RecordType>
      </attributeDescription>
      <contentType>
        <MD_CoverageContentTypeCode codeList="http://arcgis.com" codeListValue="heatMap" codeSpace="ArcGIS">heatMap</MD_CoverageContentTypeCode>
      </contentType>
      ...
    </MD_CoverageDescription>
  </contentInfo>
  ...
</MD_Metadata>
```

## Customize a metadata importer

The process of updating the XSLT stylesheets to import metadata is essentially the same as customizing the metadata exporters. If the metadata importers aren't customized, any custom values that are present in the source metadata document will not be imported to an item's ArcGIS metadata.

The steps below will walk you through both types of changes.

1. Open the ISO19139_2ArcGIS.xslt file from your C:\test folder in Visual Studio or another application that can be used to edit XML documents.
2. Locate the template that associates the Content Type codes stored in the metadata with a substitute value that is included in the exported metadata document to represent this value.

```xml
<xsl:template name="contentTypCode">
  <xsl:choose>
    <xsl:when test=". = '001'">
      <xsl:text>image</xsl:text>
    </xsl:when>
    <xsl:when test=". = '002'">
      <xsl:text>thematicClassification</xsl:text>
    </xsl:when>
    <xsl:when test=". = '003'">
      <xsl:text>physicalMeasurement</xsl:text>
    </xsl:when>
  </xsl:choose>
</xsl:template>
```

3. Add two additional xsl:when statements to cover the additional custom values that may be added to an item's metadata. If the custom values aren't recognized by this template, the content type value will not be exported.

```xml
<xsl:template name="contentTypCode">
  <xsl:choose>
    <xsl:when test=". = '001'">
      <xsl:text>image</xsl:text>
    </xsl:when>
    <xsl:when test=". = '002'">
      <xsl:text>thematicClassification</xsl:text>
    </xsl:when>
    <xsl:when test=". = '003'">
      <xsl:text>physicalMeasurement</xsl:text>
    </xsl:when>
    <xsl:when test=". = '101'">
      <xsl:text>predictedSurface</xsl:text>
    </xsl:when>
    <xsl:when test=". = '102'">
      <xsl:text>heatMap</xsl:text>
    </xsl:when>
  </xsl:choose>
</xsl:template>
```

4. Locate the XSLT template that determines how the codes associated with the MD_CoverageContentTypeCode codelist are exported. The bulk of the work is accomplished with the following statement. The namespaces that are required on the output metadata elements are not shown here to improve readability.

```xml
<xsl:when test="count (contentTyp/ContentTypCd/@value[. != '']) &gt; 1">
  <xsl:for-each select="(contentTyp/ContentTypCd/@value[. != ''])[1]">
    <xsl:variable name="code">
      <xsl:call-template name="contentTypCode"/>
    </xsl:variable>
    <xsl:variable name="codelistID">http://www.isotc211.org/2005/resources/Codelist/gmxCodelists.xml#MD_CoverageContentTypeCode</xsl:variable>
    <xsl:variable name="codespace">ISOTC211/19115</xsl:variable>
    <xsl:if test="($code != '')">
      <contentType ...>
        <MD_CoverageContentTypeCode codeList="{$codelistID}" codeListValue="{$code}" codeSpace="{$codespace}">
          <xsl:value-of select="$code"/>
        </MD_CoverageContentTypeCode>
      </contentType>
    </xsl:if>
  </xsl:for-each>
</xsl:when>
```

This template assumes that each coded value associated with the Content Type element is derived from the ISO 19115 metadata standard. When the two additional custom values that are associated with various ArcGIS raster outputs are exported, they should instead be associated with Esri identifiers.

The coded value stored in the metadata is placed into the code variable. The other variables are set to always represent specific values associated with the ISO 19115 metadata standard. 

The xsl:if statement determines that if the metadata element isn't empty, the output will contain the coded value, and the specified identifiers associated with that value. Options must be added to set the identifier variables appropriately for the standard and custom coded values. 

3. Add an xsl:choose statement within the codelistID xsl:variable declaration. Move the current URL that is always specified into the xsl:otherwise statement. Include a test for the xsl:when statement that checks to see if the code provided is greater than 100, and if so specify the URL http://arcgis.com instead.

```xml
<xsl:variable name="codelistID">
  <xsl:choose>
    <xsl:when test="(. &gt; 100)">http://arcgis.com</xsl:when>
    <xsl:otherwise>http://www.isotc211.org/2005/resources/Codelist/gmxCodelists.xml#MD_CoverageContentTypeCode</xsl:otherwise>
  </xsl:choose>
</xsl:variable>
```

4. Repeat the above process for the codespace xsl:variable declaration. Add an xsl:choose statement within to assign the text "ArcGIS" as the codespace if the code provided is greater than 100, and move the current text that is always specified into the xsl:otherwise statement. 

```xml
<xsl:variable name="codelistID">
  <xsl:choose>
    <xsl:when test="(. &gt; 100)">ArcGIS</xsl:when>
    <xsl:otherwise>ISOTC211/19115</xsl:otherwise>
  </xsl:choose>
</xsl:variable>
```

5. Next, locate the place in the exporter where any value the ArcGIS metadata element idStatus is handled during export. Following its xsl:for-each statement, add a new xsl:for-each statement that handles the custom tracking information content, if it is present. Within that, add a separate xsl:for-each statement that selects and handles each of the custom tracking elements, if they are present and have content.

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

6. For the trackingStatus element, place its value into a variable. Use an xsl:if statement to ensure a value is present. If so, add elements to the XML output that contain this value. 

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus>
        <COM_CertStatusCode>
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

The output XML elements must be associated with all of the namespaces as determined by the ISO 19139 metadata implementation specification's requirements. These namespace declarations must be made on the certificationStatus element, but were omitted in the code shown above for readability. If the namespace declarations are omitted on output elements, the XSLT transformation will not complete successfully. They need to be specified as follows:

```xml
<certificationStatus xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
```

7. In ISO 19139 metadata, coded values are expected to have a codespace that indicates the origin of the coded value specification, as well as the codelist's identifier. These custom values represent a custom codelist that might be included in a community profile. Add codespace, codeList, and codeListValue attributes to the output elements. The codespace and codeList attributes should provide suitable references for the community profile that is being followed. 

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus>
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="{$code}" codeSpace="CommunityStandard">
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

The final result for the trackingStatus element is represented below:

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    <xsl:variable name="code"><xsl:value-of select="."/></xsl:variable>
    <xsl:if test="($code != '')">
      <certificationStatus xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="{$code}" codeSpace="CommunityStandard">
          <xsl:value-of select="$code"/>
        </COM_CertStatusCode>
      </certificationStatus>
    </xsl:if>
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
  </xsl:for-each>
</xsl:for-each>
```

8. Add similar handling for the trackingPosition element. Since this custom element is a text string, place its content into a gco:CharacterString element as specified by the ISO 19139 metadata implementation specification.  

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    ...
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
    <certificationGroup>
      <gco:CharacterString>
        <xsl:value-of select="."/>
      </gco:CharacterString>
    </certificationGroup>
  </xsl:for-each>
</xsl:for-each>
```

With the required output namespaces are added to the output elements, the final result for the trackingPosition element is represented below:

```xml
<xsl:for-each select="/metadata/myData">
  <xsl:for-each select="trackingStatus[. != '']">
    ...
  </xsl:for-each>
  <xsl:for-each select="trackingPosition[. != '']">
        <certificationGroup xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
          <gco:CharacterString>
            <xsl:value-of select="."/>
          </gco:CharacterString>
        </certificationGroup>
  </xsl:for-each>
</xsl:for-each>
```

9. Save the changes to the ArcGIS_2ISO19139custom.xslt file and close it.
10. Ensure you are using the CustomMetadataEditor1 Metadata Toolkit Editor metadata style in ArcGIS Pro.
11. Open a project, and in the Catalog view, browse to and select an item with metadata content that was added by the custom metadata editor pages. 
12. On the Catalog tab on the ribbon, in the Metadata group, click Export. Click the Type of metadata to export drop-down list and click CustomMetadataEditor1 Metadata Toolkit Editor.
13. In the Export metadata to text box, type the path and file name of the output XML file that will be created, e.g. "C:\test\itemMetadata_export.xml", and click OK.
14. In Windows Explorer, browse to the output location and open the output XML file in Visual Studio or another application that can be used to edit XML documents. The XML file includes the following content

```xml
<MD_Metadata xmlns="http://www.isotc211.org/2005/gmd" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gts="http://www.isotc211.org/2005/gts" xmlns:srv="http://www.isotc211.org/2005/srv" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  ...
  <identificationInfo>
    <MD_DataIdentification>
      ...
      <certificationStatus>
        <COM_CertStatusCode codeList="CommunityCertificationTracking" codeListValue="reviewed" codeSpace="CommunityStandard">reviewed</COM_CertStatusCode>
      </certificationStatus>
      <certificationGroup>
        <gco:CharacterString>Dept. 200</gco:CharacterString>
      </certificationGroup>
      ...
    </MD_DataIdentification>
  </identificationInfo>
  <contentInfo>
    <MD_CoverageDescription>
      <attributeDescription>
        <gco:RecordType>estimate</gco:RecordType>
      </attributeDescription>
      <contentType>
        <MD_CoverageContentTypeCode codeList="http://arcgis.com" codeListValue="heatMap" codeSpace="ArcGIS">heatMap</MD_CoverageContentTypeCode>
      </contentType>
      ...
    </MD_CoverageDescription>
  </contentInfo>
  ...
</MD_Metadata>
```

