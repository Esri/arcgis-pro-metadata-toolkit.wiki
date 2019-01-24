The ArcGIS Pro metadata editor displays an item’s metadata using an XSLT 1.0 stylesheet. Two metadata stylesheets are provided and used to display metadata. They are installed at ProInstallLocation\Resources\Metadata\Stylesheets. The ArcGISPro.xsl stylesheet is only used by the Item Description metadata style. It displays the same content that is visible on the ArcGIS Online and ArcGIS Enterprise portal item pages, and that is indexed for searching in ArcGIS for Desktop, ArcGIS Pro, ArcGIS Online, and ArcGIS Enterprise portals. 

The ArcGISProFull.xsl stylesheet is used by all other metadata styles provided with ArcGIS Pro, which are associated with different metadata standards. It displays the item description and complete ArcGIS metadata. Any other content that may be present in the item's metadata will not be displayed, including any custom metadata content and any FGDC CSDGM-formatted metadata content that remains after being upgraded to the ArcGIS format. 

A third XSLT stylesheet, XML.XSL, is also available, and is used only in specific circumstances. This stylesheet provides a representation of the metadata XML document in an HTML page. This can be considered an example of a custom metadata stylesheet. This view of metadata can be very useful, particularly when developing customizations through the metadata toolkit. 

If ArcGIS Pro determines that an item's metadata document is not in the ArcGIS metadata format, the metadata content is contains will not be displayed. A message will appear identifying the format of metadata that it believes it found along with a link that will let you open the metadata document in a Web browser window. If the item is being accessed from an archive and it contains metadata created with an unsupported version of ArcGIS for Desktop or another application, a message will indicate if it is possible to upgrade the metadata content to the ArcGIS metadata format.

If custom metadata content is added to the item's metadata using a custom metadata editor, the metadata display will also have to be customized to display this content.

**In this topic:**
- [Change the stylesheet used to display metadata](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Change-the-stylesheet-used-to-display-metadata)
- [Update a stylesheet to display custom values](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Update-a-stylesheet-to-display-custom-values)
- [Requirements for custom XSLT stylesheets](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Requirements-for-custom-XSLT-stylesheets)
- [Understanding the XSLT stylesheets in ArcGIS Pro](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display#Understanding-the-XSLT-stylesheets-in-ArcGIS-Pro)

## Change the stylesheet used to display metadata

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
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

In this case, the Config.daml file defines a custom metadata editor add-in, but it references the sections and pages in the metadata editor that are included with ArcGIS Pro instead of the equivalent sections and pages that are included in the metadata toolkit.


## Update a stylesheet to display custom values

32. Customize the appropriate metadata display stylesheet to recognize the custom code. In the <ArcGIS Installation Location>\Metadata\Stylesheets\ArcGIS_Imports folder, make a copy of the codelists.xslt file. Rename the copied file codelists_installed.xslt, for example; this preserves the original file installed by ArcGIS for Desktop in case it is needed at a later time. 
33. Open the codelist.xslt file in Visual Studio. 
34. In the codelist.xslt file, locate the XSLT template that determines how the codes associated with the MD_CoverageContentTypeCode are displayed. 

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

The code stored in the metadata is passed to the template using the code parameter. The xsl:choose statement determines which phrase will be displayed for each code that it knows about. If another code is stored in the metadata, the code itself is displayed. Another option must be added to display an appropriate phrase when the custom code occurs in the metadata. 

35. Add another xsl:when statement to the template that associates the custom code with the phrase that appears in the metadata editor’s drop-down list.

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

36. Save the changes that have been made to the codelist.xslt file.
37. In the ArcGIS for Desktop application you are using, click another tab and click the Description tab again. The updated XSLT stylesheet will now be used to display the custom codelist value.

_IMAGE_

This above set of customizations can be shared with other people by providing them with the CustomMetadataEditor.dll, the custom metadata style configuration file, and the custom codelist.xslt file, which must be installed correctly within the <ArcGIS Installation Location> folder. This is an appropriate solution if the codelist is fairly small, the drop-down list must only be modified once, and it is unlikely that the values will change again. 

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

## ArcGIS metadata stylesheets support localization

The stylesheets provided with ArcGIS for Desktop also support localization using standard software methods. To accomplish this, all headings and other default strings are derived from resource files. 

_IMAGE_

In the ItemDescription.xslt stylesheet, the Tags heading pictured in the above illustration is identified by the following resource string identifier: &lt;res:idTags /&gt;. The ArcGIS metadata editor substitutes the idTags resource string for this element in the metadata display. When the language of ArcGIS for Desktop is changed using the ArcGIS Administrator, these headings and default strings are displayed in the specified language. This capability is only available in ArcGIS software and not if the stylesheet is used in an external application.

These string resources can be translated using the same ArcGIS for Desktop localization mechanisms used in other parts of the software. An Esri distributor who wants to localize the text for this heading would translate the idTags string in the ArcGIS metadata editor’s XsltResources library. Localization resources are only available to Esri distributors; if they aren’t available to you, change this text in your custom metadata editor by replacing the resource string identifier in the XSLT stylesheet with the text you prefer to use instead. 
