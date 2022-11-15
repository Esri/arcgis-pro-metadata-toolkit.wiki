The ArcGIS Pro metadata editor displays an item’s metadata using an XSLT 1.0 stylesheet. Two metadata stylesheets are provided and used to display metadata. They are installed at ProInstallLocation\Resources\Metadata\Stylesheets. The ArcGISPro.xsl stylesheet is only used by the Item Description metadata style. It displays the same content that is visible on the ArcGIS Online and ArcGIS Enterprise portal item pages, and that is indexed for searching in ArcGIS for Desktop, ArcGIS Pro, ArcGIS Online, and ArcGIS Enterprise portals. 

The ArcGISProFull.xsl stylesheet is used by all other metadata styles provided with ArcGIS Pro, which are associated with different metadata standards. It displays the item description and complete ArcGIS metadata. Any other content that may be present in the item's metadata will not be displayed, including any custom metadata content and any FGDC CSDGM-formatted metadata content that remains after being upgraded to the ArcGIS format. 

A third XSLT stylesheet, XML.XSL, is also available, and is used only in specific circumstances. This stylesheet provides a representation of the metadata XML document in an HTML page. This can be considered an example of a custom metadata stylesheet. This view of metadata can be very useful, particularly when developing customizations through the metadata toolkit. 

If ArcGIS Pro determines that an item's metadata document is not in the ArcGIS metadata format, the metadata content is contains will not be displayed. A message will appear identifying the format of metadata that it believes it found along with a link that will let you open the metadata document in a Web browser window. If the item is being accessed from an archive and it contains metadata created with an unsupported version of ArcGIS for Desktop or another application, a message will indicate if it is possible to upgrade the metadata content to the ArcGIS metadata format.

If custom metadata content is added to the item's metadata using a custom metadata editor, the metadata display will also have to be customized to display this content.

**In this topic:**
- [Use a different stylesheet to display metadata](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Use-a-different-stylesheet-to-display-metadata)
- [Requirements for custom XSLT stylesheets](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Requirements-for-custom-XSLT-stylesheets)
- [Understanding the XSLT stylesheets in ArcGIS Pro](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Understanding-the-XSLT-stylesheets-in-ArcGIS-Pro)
- [Update the Pro metadata display for a custom codelist](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Update-the-Pro-metadata-display-for-a-custom-codelist)

## Use a different stylesheet to display metadata

As discussed in [Configuring a metadata style](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in#Configuring-a-metadata-style), you can change the XSLT stylesheet that is used to display metadata by updating the viewerXslt property in the Config.daml file. 

For example, open the Visual Studio project created when you [built your first metadata editor add-in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). Update the Config.daml file to reference the XML.XSL stylesheet that is provided with ArcGIS Pro. This change is illustrated in the example below. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
          <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformStyle>ISO19139</tranformStyle>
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

XSLT stylesheets can also be referenced using a fully-qualified path to a mapped network drive that provides metadata or other organizational resources. They can also be referenced as a UNC path. While they can reference an XSLT that is available from a URL, accessing this resource via the Internet may cause a problem with performance and would not be able to be used when the Internet or Intranet is not available. 

Build the CustomMetadataEditor1 project as described in [Build your first ArcGIS metadata editor add in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). An .esriAddinX file is created and automatically added to ArcGIS Pro.

If you haven't selected the custom metadata editor's metadata style yet in ArcGIS Pro, start the application and click Settings on the Start Page. Click Options, and click the Metadata tab in the Options dialog box. Click the custom metadata style in the drop-down list, for example, CustomMetadataEditor1 Metadata Toolkit Editor, then click OK. 

After this change, when you display an item's metadata in the Catalog view's Details panel, you will see it represented as an XML document instead of as an HTML page. The change takes effect immediately.

![Display metadata as an XML document](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/custom_metadata_display_xml.png "Display metadata as an XML document")

## Requirements for custom XSLT stylesheets

The ArcGIS metadata editor and the ArcGIS Pro metadata display are based on Microsoft .NET Framework, which only supports XSLT 1.0. Only XSLT 1.0 stylesheets can be used to display and transform an item's metadata. 

Any custom stylesheets that are created to display metadata must be created in a manner that is consistent with Microsoft .NET Framework. For example, an XSLT 1.0 stylesheet that works in XML Spy or a web browser to display metadata stored in XML format may not work as-is in ArcGIS Pro due to .NET Framework requirements. Some modifications may be required. In the same manner, a stylesheet that works to display metadata in ArcGIS Pro may not work outside of ArcGIS Pro in an application that is not based on .NET Framework.

The capabilities of XSLT 1.0 are unable to address all requirements for displaying metadata in ArcGIS Pro. As a result, the ArcGIS Pro metadata editor and the methods that are available in the ArcGIS Pro .NET SDK to transform metadata using an XSLT stylesheet provide some custom XSLT functions that can be used to process and format ArcGIS metadata XML content. 

For example, HTML-style descriptions must be supported for publication to ArcGIS Online and ArcGIS Enterprise portals. When you provide an abstract for an item using the Item Description page’s Description element you can mark up your text using different font faces, add links, bullets, and so on. This content is stored in ArcGIS metadata as escaped HTML. Custom XSLT functions are used to decode the escaped HTML for display, and also to strip out the HTML markup before exporting the content to a standard metadata format. These custom functions are not available outside the ArcGIS Pro metadata editor and the ArcGIS Pro .NET SDK.

The stylesheets that were provided with ArcGIS Desktop 9.x for displaying metadata do not use W3C-compliant technology. They do not work in Microsoft .NET Framework; therefore, they do not work in ArcGIS Pro. They also do not work in current web browsers to display the contents of XML files. Also, the HTML pages produced by some of the stylesheets do not work in current web browsers. If you created a custom stylesheet to display metadata in an unsupported version of ArcGIS for Desktop, you must upgrade the format of that stylesheet to XSLT 1.0 before it can be used in ArcGIS Pro.

## Understanding the XSLT stylesheets in ArcGIS Pro

If you look at the ArcGISPro.xsl stylesheet in an XML editing application, you can see it imports several auxiliary XSLT stylesheets provided in the ProInstallLocation\Resources\Metadata\Stylesheets\ArcGIS_Imports folder. These stylesheets perform a variety of operations as described in the table below, including setting HTML styles for display, interpreting codelist values, and handling different sets of metadata elements. 

| XSLT File | Explanation |
| ---- | ---- |
| ArcGIS_Imports/ArcGISmetadataPro.xslt | Places metadata content stored in the ArcGIS metadata format on the page in a specific order. Used by the ArcGISProFull.xsl stylesheet. |
| ArcGIS_Imports/auxLangCountryPro.xslt | Provides templates that evaluate two-letter and three-letter country codes and language codes defined in the ISO 3166 and ISO 632 standards, and return the appropriate country or language name to display in place of the code. Used by the generalPro.xslt stylesheet. |
| ArcGIS_Imports/auxUCUMPro.xslt | Provides templates that evaluate unit-of-measure codes that follow the Unified Code for Units of Measure convention, and return the appropriate unit name to display in place of the code. Used by the generalPro.xslt stylesheet. |
| ArcGIS_Imports/codelistsPro.xslt | Provides templates that handle coded values stored in elements. The coded values include those defined in the ISO 19115, ISO 19139, and FGDC CSDGM standards, the INSPIRE Metadata Directive, the North American Profile of ISO 19115, and in ArcGIS metadata. They evaluate the code and return an appropriate phrase to display in its place. Used by the generalPro.xslt stylesheet. |
| ArcGIS_Imports/elementHeadingsPro.xslt | Associates ArcGIS metadata elements with resource strings compiled into ArcGIS Pro and provided with language packs. The appropriate text for each element is returned in the language that is currently being used by ArcGIS Pro. The returned value is placed on the HTML page. Used by the ArcGISPro.xsl and ArcGISProFull.xsl stylesheets. |
| ArcGIS_Imports/generalPro.xslt | Provides templates for handling different data types in a consistent manner such as displaying True or False instead of a 1 or 0 for boolean values, and displaying URLs or email addresses as links. Used by the ArcGISPro.xsl and ArcGISProFull.xsl stylesheets. |
| ArcGIS_Imports/geoprocessingPro.xslt | Provides templates that display ArcGIS metadata content that exclusively describes geoprocessing tools. Used by the ArcGISPro.xsl and ArcGISProFull.xsl stylesheets. |
| ArcGIS_Imports/htmlHeaderPro.xslt | Defines the CSS styles that are used to display content on the HTML page, and JavaScript that is used to expand and collapse sections of the HTML page. Used by the ArcGISPro.xsl and ArcGISProFull.xsl stylesheets. |
| ArcGIS_Imports/ItemDescriptionPro.xslt | Places ArcGIS metadata elements associated with an item's concise description on the page in a specific order. Used by the ArcGISPro.xsl and ArcGISProFull.xsl stylesheets. |
| ArcGIS_Imports/XML.XSLT | Provides templates that display the structure of an XML file as an HTML document. Includes CSS styles that are used only when displaying this content, and javascript that is used to expand and collapse sections of the XML document tree. Used by the XML.XSL stylesheet. | 

### ArcGIS Pro metadata stylesheets support localization

The stylesheets provided with ArcGIS Pro support localization using standard software methods. To accomplish this, all headings and other default strings are derived from resource files. The resource strings are translated, and the translated resources are provided using language packs. 

The stylesheets used to display metadata in ArcGIS Pro identify the resource string to use by specifying a resource string identifier using one of two methods:
- &lt;res:idTags /&gt; - the ArcGIS Pro metadata editor substitutes the idTags resource string for the XSLT element.
- &lt;xsl:value-of select="res:str('idCitation')"/&gt; - the ArcGIS Pro metadata editor returns the value of the idCitation resource string.

In both cases the res namespace indicates the presence of a resource string identifier. The resource string is returned in the appropriate language for ArcGIS Pro, and the resource string is added to the HTML page. When the language of ArcGIS Pro is changed, these headings and default strings appear in the appropriate language. The screenshot below shows several headings and default strings indicating no metadata is available in that element.

![English default text](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/metadata_display_english_strings.png "English default text")

When the Japanese language pack is installed and the language of ArcGIS Pro is changed to Japanese, the ArcGIS Pro metadata editor retrieves the Japanese string resources and returns those to the XSLT stylesheets for displaying metadata. Because the returned strings are different the HTML page that is generated shows Japanese text instead of the English text even though the same XSLT stylesheet is used.

![Japanese default text](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/metadata_display_japanese_strings.png "Japanese default text")

This capability is only available in ArcGIS Pro. It is not available if the stylesheet is used in an external application.

If you customize the ArcGIS Pro stylesheets that are used to display metadata, any text that you add will remain in its original language even if other values in the metadata display change to another language. Keep this in mind when you decide how you customize the metadata display. 

## Update the Pro metadata display for a custom codelist

After [updating the Content page in the metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-values-in-a-list#Update-the-metadata-editor-page) to include a custom codelist value, the metadata display will only show the coded value itself in the metadata. However, you can update the XSLT stylesheets that are used to create the metadata HTML display to display the same phrase that you see in the metadata editor when the custom code is present.

1. Copy the ArcGISProFull.xsl file and the ArcGIS_Imports folder from the ProInstallationLocation\Resources\Metadata\Stylesheets folder to another location to which you have write access such as C:\test.
2. Open the ArcGIS_Imports\codelists.xslt file from your C:\test folder in Visual Studio or another application that can be used to edit XML documents.
3. In the codelist.xslt file, locate the XSLT template that determines how the codes associated with the MD_CoverageContentTypeCode codelist are displayed. 

```xml
<xsl:template name="MD_CoverageContentTypeCode">
  <xsl:param name="code" />
  <xsl:choose>
    <xsl:when test="$code = '001'"><res:idImg/></xsl:when>
    <xsl:when test="$code = '002'"><res:idThematicClass/></xsl:when>
    <xsl:when test="$code = '003'"><res:idPhysMeas/></xsl:when>
    <xsl:otherwise><xsl:value-of select="$code"/></xsl:otherwise>
  </xsl:choose>
</xsl:template>
```

The code stored in the metadata is passed to the template using the code parameter. The xsl:choose statement determines which phrase will be displayed for each code that it knows about. If the code doesn't match the known options, the code itself is displayed. Another option must be added to display an appropriate phrase when the custom code occurs in the metadata. 

4. Add another xsl:when statement to the template that associates the custom code with the phrase that appears in the metadata editor’s drop-down list.

```xml
<xsl:template name="MD_CoverageContentTypeCode">
  <xsl:param name="code" />
  <xsl:choose>
    <xsl:when test="$code = '001'"><res:idImg/></xsl:when>
    <xsl:when test="$code = '002'"><res:idThematicClass/></xsl:when>
    <xsl:when test="$code = '003'"><res:idPhysMeas/></xsl:when>
    <xsl:when test="$code = '101'">Predicted Surface</xsl:when>
    <xsl:otherwise><xsl:value-of select="$code"/></xsl:otherwise>
  </xsl:choose>
</xsl:template>
```

5. Save the changes to the codelist.xslt file and close it.
6. Update the Config.daml file in your CustomMetadataEditor1 Visual Studio project to reference your local copy of the ArcGISProFull.xsl stylesheet in your C:\test folder. This change is illustrated in the example below. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="CustomMetadataEditor1_metadataEditor_toolkit" className="ToolkitMetadataEditor">
      <content type="ToolkitEditor" displayName="CustomMetadataEditor1 Metadata Toolkit Editor" id="...">
        <metadataConfig ArcGISProfile="ISO19139" ValidatePages="True">
          <validationNamespaceURI>http://www.isotc211.org/2005/gmd</validationNamespaceURI>
          <validationSchemaURL>http://www.isotc211.org/schemas/2005/gmd/metadataEntity.xsd</validationSchemaURL>
          <tranformStyle>ISO19139</tranformStyle>
          <viewerXslt>C:\test\ArcGISProFull.xsl</viewerXslt>
          <editor>
            ...
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

7. Build the CustomMetadataEditor1 project. 
8. Start ArcGIS Pro and set the application to use the custom metadata style provided by the add-in you just built. 
9. Open the project you used to test the customizations that were made to the drop-down list in the metadata editor.  
10. Click Project in the Catalog view's Contents pane, or browse to the item whose metadata was edited. The metadata display now shows the phrase "Predicted Surface" instead of the custom code that was added by the metadata editor.

    ![Display custom codelist value](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/master/MetadataToolkit/Images/custom_metadata_display_codelist.png "Display custom codelist value")