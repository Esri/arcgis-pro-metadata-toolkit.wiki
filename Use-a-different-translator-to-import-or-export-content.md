Adding custom values to metadata for items used within your organization is sufficient if you have no requirement to share that metadata with others. Sometimes the custom values added are required when you share metadata for items within a specific community. 

When your metadata contains custom elements or values, you must update the metadata display because the XSLT stylesheets used by ArcGIS Pro to display metadata don't know about the custom elements or values. Similarly, the XSLT stylesheets used by ArcGIS Pro to import and export metadata don't know about the custom elements or values and must also be updated. Otherwise, the custom content will not be included in the metadata you share with your community.

**In this topic:**
- [Understanding the ArcGIS Pro XSLT translators](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Use-a-different-translator-to-import-or-export-content#Understanding-the-ArcGIS-Pro-XSLT-translators)
- [Customize the metadata translators](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Use-a-different-translator-to-import-or-export-content#Customize-the-metadata-translators)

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

## Customize the metadata translators

If you want to modify the manner in which ArcGIS metadata is exported, make a copy of one of the XSLT transformation files, and modify the copied file as appropriate. Very few modifications should be needed to support the portions of your profile that are different from the base standard. After creating a custom XSLT transformation to export metadata for your community, you must also create a translator XML file that calls the appropriate XSLT transformation. For example, if your custom XSLT is named ArcGIS2ANZLIC.xsl, you would create a translator XML file as follows:

```xml
<translator name="ARCGIS to ANZLIC" xslt="Transforms\ArcGIS2ANZLIC.xsl" logLevel="error" stopOnErrors="no">
  <!-- empty -->
</translator>
```

An example of a custom metadata translator is provided with this toolkit. A custom Translator configuration file is provided, which references the custom XSLT transformation. The XSLT transformation that actually exports the metadata content was created by copying ArcGIS2FGDC.xsl and modifying the copied file. Handling for the Metadata Standard Name element, metstdn, and Metadata Standard Version element, metstdv, is changed to record a custom metadata profile name in those elements instead of the name and version of the base CSDGM metadata standard when metadata is exported. Elements are also added on export to identify the document that defines the custom CSDGM profile associated with the custom metadata style.

To use this translator, store a copy of the XSLT file in the <ArcGIS Installation Location>\Metadata\Translator\Transforms folder, and store a copy of the translator XML file in the <ArcGIS Installation Location>\Metadata\Translator folder. Then create a custom metadata style that uses this translator to export metadata. 
