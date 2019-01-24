The ArcGIS Pro metadata editor displays an item’s metadata using an XSLT 1.0 stylesheet. Two metadata stylesheets are provided and used to display metadata. They are installed at <ArcGIS Pro Installation Location>\Resources\Metadata\Stylesheets. The ArcGISPro.xsl stylesheet is only used by the Item Description metadata style. It displays the same content that is visible on the ArcGIS Online and Enterprise portal item pages, and that is indexed for searching in ArcGIS for Desktop, ArcGIS Pro, ArcGIS Online, and ArcGIS Enterprise portals. 

The ArcGISProFull.xsl stylesheet is used by all other metadata styles provided with ArcGIS Pro, which are associated with different metadata standards. It displays the item description and complete ArcGIS metadata. Any other content that may be present in the item's metadata will not be displayed, including any custom metadata content and any FGDC CSDGM-formatted metadata content that remains after being upgraded to the ArcGIS format. 

A third XSLT stylesheet, XML.XSL, is also available, and is used only in specific circumstances. This stylesheet provides a representation of the metadata XML document in an HTML page.

If ArcGIS Pro determines that an item's metadata document is not in the ArcGIS metadata format, the metadata content is contains will not be displayed. A message will appear identifying the format of metadata that it believes it found along with a link that will let you open the metadata document in a Web browser window. If the item is being accessed from an archive and it contains metadata created with an unsupported version of ArcGIS for Desktop or another application, a message will indicate if it is possible to upgrade the metadata content to the ArcGIS metadata format.

If custom metadata content is added to the item's metadata using a custom metadata editor, the metadata display will also have to be customized to display this content.

## Creating a custom XSLT stylesheet

The ArcGIS metadata editor and the metadata geoprocessing tools are based on Microsoft .NET Framework, which only supports XSLT 1.0. Only XSLT 1.0 stylesheets can be used to display and transform metadata. 

The stylesheets used for display in ArcGIS must be created in a manner that is consistent with Microsoft .NET Framework. For example, an XSLT 1.0 stylesheet that works in XML Spy or Firefox to display metadata stored in XML format may not work as is in ArcGIS due to .NET Framework requirements. Some modifications may be required for the stylesheet to work within ArcGIS. In the same manner, a stylesheet that works to display metadata in ArcGIS may not work outside of ArcGIS in an application that is not based on .NET Framework.

The capabilities of XSLT 1.0 are unable to address all requirements for displaying metadata in ArcGIS 10.x. As a result, the ArcGIS metadata editor and the XSLT Transformation geoprocessing tool provide some custom XSLT functions that are used to process and format ArcGIS metadata XML content for display. 

For example, HTML-style descriptions must be supported for publication to ArcGIS Online and Portal for ArcGIS. When you provide an abstract for an item using the Item Description page’s Description element you can mark up your text using different font styles, add links, and so on. This content is stored in ArcGIS metadata as escaped HTML. Custom XSLT functions are used to decode the escaped HTML for display, and also to strip out the HTML markup before exporting the content to a standard metadata format. These custom functions are not available outside the ArcGIS metadata editor and the XSLT Transformation geoprocessing tool.

An example of a custom metadata stylesheet is provided with this toolkit, XML.xsl. This stylesheet was created by copying ArcGIS.xsl. Instead of importing all of the auxiliary XSLT stylesheets, it only imports XML.xslt, which handles all aspects of displaying an XML document’s format. All the logic for determining the type of metadata display is removed. The XML structure in which metadata is made available to the ArcGIS metadata editor is always displayed. This view of metadata can be very useful, particularly when developing customizations. To use this stylesheet, store a copy of the XML.xsl file in the <ArcGIS Installation Location>\Metadata\Stylesheets folder. Then create a custom metadata style that uses this stylesheet for display. 

If you look at the ArcGIS Pro stylesheets in an XML editing application, you can see that they imports several auxiliary XSLT stylesheets stored in the <ArcGIS Pro Installation Location>\Resources\Metadata\Stylesheets\ArcGIS_Imports folder. These stylesheets perform a variety of operations as described in the table below, including setting HTML styles for display, interpreting codelist values, and handling different sets of metadata elements. The XSLT templates used for display are determined based on tests that assess the type of XML that is present. 

A list of all the XSLT 1.0 stylesheets provided with ArcGIS for Desktop and used to display metadata content is provided below.


| XSLT File | Explanation |
| ---- | ---- |
| ArcGIS.xsl | Displays an item's complete metadata content. It is referenced by all metadata styles except the default Item Description style. |
| ArcGIS_ItemDescription.xsl | Displays only a concise description of the item. It is referenced by the default Item Description metadata style. |
| ArcGIS_Imports/auxCountries.xslt | Provides templates that evaluate two-letter and three-letter country codes and displays the appropriate country name in their place. |
| ArcGIS_Imports/auxLanguages.xslt | Provides templates that evaluate two-letter and three-letter language codes and displays the appropriate language name in their place. |
| ArcGIS_Imports/auxUCUM.xslt | Provides templates that evaluate unit-of-measure codes that follow the Unified Code for Units of Measure convention, and display the appropriate unit name in place of the code. |
| ArcGIS_Imports/codelists.xslt | Provides templates that handle elements that store coded values. They evaluate the code stored in the element and display the appropriate text in its place. |
| ArcGIS_Imports/ESRIISO2.xslt | Provides templates that display metadata content stored in the ArcGIS metadata format. |
| ArcGIS_Imports/FGDC.xslt | Provides templates that display metadata content stored in the FGDC CSDGM XML format. |
| ArcGIS_Imports/general.xslt | Defines the styles and JavaScript used by the HTML page, and provides templates for handling different data types in a consistent manner. For ArcGIS metadata elements, identifies the labels to be placed on the HTML page when displaying their content. |
| ArcGIS_Imports/geoprocessing.xslt | Provides templates that display ArcGIS metadata content that exclusively describes geoprocessing tools. |
| ArcGIS_Imports/ISO19139.xslt | Provides templates that display metadata content stored in the ISO 19139 XML format. |
| ArcGIS_Imports/ItemDescription.xslt | Provides templates that create the concise description displayed at the top of the page by both the ArcGIS.xsl and ArcGIS_ItemDescription.xsl stylesheets. |
| ArcGIS_Imports/XML.xslt | Provides templates that display the structure of an XML file as an HTML document. Used by the ArcGIS.xsl stylesheet to display the contents of XML files that don't follow the ArcGIS metadata format, the FGDC CSDGM XML format or the ISO 19139 XML format. |

## ArcGIS metadata stylesheets support localization

The stylesheets provided with ArcGIS for Desktop also support localization using standard software methods. To accomplish this, all headings and other default strings are derived from resource files. 

_IMAGE_

In the ItemDescription.xslt stylesheet, the Tags heading pictured in the above illustration is identified by the following resource string identifier: <res:idTags />. The ArcGIS metadata editor substitutes the idTags resource string for this element in the metadata display. When the language of ArcGIS for Desktop is changed using the ArcGIS Administrator, these headings and default strings are displayed in the specified language. This capability is only available in ArcGIS software and not if the stylesheet is used in an external application.

These string resources can be translated using the same ArcGIS for Desktop localization mechanisms used in other parts of the software. An Esri distributor who wants to localize the text for this heading would translate the idTags string in the ArcGIS metadata editor’s XsltResources library. Localization resources are only available to Esri distributors; if they aren’t available to you, change this text in your custom metadata editor by replacing the resource string identifier in the XSLT stylesheet with the text you prefer to use instead. 

## Stylesheets created for ArcGIS Desktop 9.x

The stylesheets that were provided with ArcGIS Desktop 9.3.1 for displaying metadata do not use W3C-compliant technology. They do not work in Microsoft .NET Framework; therefore, they do not work in ArcGIS 10.x. The 9.3.1 stylesheets do not work in current web browsers to display the contents of XML files. Also, the HTML pages produced by some of the stylesheets do not work in current web browsers. If you created a custom stylesheet to display metadata in ArcGIS Desktop 9.3.1, you must upgrade the format of that stylesheet to XSLT 1.0 before it can be used in ArcGIS 10.x.
