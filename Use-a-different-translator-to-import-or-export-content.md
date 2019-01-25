**Note:** These customizations have not addressed customizing the exporter used to transform the item’s ArcGIS metadata into a standard metadata XML format to recognize and handle the custom codelist values appropriately. If the exporter is not customized to recognize the new values and the item’s metadata is exported to a standard format, any elements that contain custom values will not be included in the standard-format XML document that is produced.

Use the Export Metadata geoprocessing tool to export an item’s ArcGIS metadata to the appropriate standard metadata XML format. When you run this tool, the Translator parameter doesn’t directly reference the XSLT that performs the transformation. Instead, it references an XML configuration file—a Translator—that identifies what operations to perform. The Translator files used by the current version of ArcGIS for Desktop to export metadata only perform one operation; they call an XSLT 1.0 stylesheet to perform the transformation. 

## XSLT-based translators provided with ArcGIS for Desktop

The Translator files provided with ArcGIS for Desktop are installed at <ArcGIS Installation Location>\Metadata\Translator. The XSLT transformations that export ArcGIS metadata to a standard-formatted XML file are installed at <ArcGIS Installation Location>\Metadata\Translator\Transforms. 

The translator used by the FGDC CSDGM Metadata style is ARCGIS2FGDC.xml. It calls the ArcGIS2FGDC.xsl XSLT transformation to export ArcGIS metadata to an FGDC-formatted XML file.

The translator used by the ISO 19139 Metadata Implementation Specification, North American Profile of ISO 19115 2003, and INSPIRE Metadata Directive metadata styles is ARCGIS2ISO19139.xml. It calls the ArcGIS2ISO19139.xsl XSLT transformation to export ArcGIS metadata to an ISO 19139-formatted XML file in a manner that is appropriate for each of these metadata styles. 

For transformations performed using XSLT, the translator XML file contains very little information. The ArcGIS to ISO 19139 translator XML file has the following format:

```xml
<translator name="ARCGIS to ISO19139" xslt="Transforms\ArcGIS2ISO19139.xsl" logLevel="error" stopOnErrors="no">
  <!-- empty -->
</translator>
```

The important information in this file is provided in the xslt attribute on the root element of the XML file, translator. The xslt attribute identifies which XSLT file stored in the <ArcGIS Installation Location>\Metadata\Translator directory should be used to transform the item’s metadata.

## Customizing an XSLT transformation

If you want to modify the manner in which ArcGIS metadata is exported, make a copy of one of the XSLT transformation files, and modify the copied file as appropriate. Very few modifications should be needed to support the portions of your profile that are different from the base standard. After creating a custom XSLT transformation to export metadata for your community, you must also create a translator XML file that calls the appropriate XSLT transformation. For example, if your custom XSLT is named ArcGIS2ANZLIC.xsl, you would create a translator XML file as follows:

```xml
<translator name="ARCGIS to ANZLIC" xslt="Transforms\ArcGIS2ANZLIC.xsl" logLevel="error" stopOnErrors="no">
  <!-- empty -->
</translator>
```

An example of a custom metadata translator is provided with this toolkit. A custom Translator configuration file is provided, which references the custom XSLT transformation. The XSLT transformation that actually exports the metadata content was created by copying ArcGIS2FGDC.xsl and modifying the copied file. Handling for the Metadata Standard Name element, metstdn, and Metadata Standard Version element, metstdv, is changed to record a custom metadata profile name in those elements instead of the name and version of the base CSDGM metadata standard when metadata is exported. Elements are also added on export to identify the document that defines the custom CSDGM profile associated with the custom metadata style.

To use this translator, store a copy of the XSLT file in the <ArcGIS Installation Location>\Metadata\Translator\Transforms folder, and store a copy of the translator XML file in the <ArcGIS Installation Location>\Metadata\Translator folder. Then create a custom metadata style that uses this translator to export metadata. 
