# ArcGIS Pro Metadata Toolkit

Extend ArcGIS Pro with ArcGIS Pro Metadata Toolkit. The ArcGIS Pro Metadata Toolkit is based on the add-in and configurations extensibility pattern. This toolkit provides resources to support customizing the pages that appear in the ArcGIS Pro metadata editor to suit your organizational, community, or regional requirements. Your modifications can be distributed as an add-in.

***

**In this topic**
* [Introduction](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki#intro)
* [Requirements](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki#requirements)
* [Installing ArcGIS Pro Metadata Toolkit](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki#installing-arcgis-pro-metadata-toolkit)
* [ArcGIS Pro Metadata Toolkit components](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki#arcgis-pro-metadata-toolkit-components)
* [ArcGIS Pro Metadata Toolkit templates](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki#arcgis-pro-metadata-toolkit-templates)

## Introduction[](#intro)

The ArcGIS Metadata Toolkit provides information and supports the following activities relating to the creation and management of metadata in the ArcMap, ArcCatalog, and ArcGlobe ArcGIS for Desktop applications. Customization of the metadata experience in ArcGIS Pro is not supported by this toolkit.

- Document the XML format in which an item’s metadata is made available to the metadata editor.
- Change the manner in which metadata is displayed.
- Change the settings used to populate the metadata geoprocessing tools when buttons are clicked in the Description tab.
    - Specify the Translator used to export metadata to a standard XML format.
    - Specify if and how the metadata may be validated using an XML Schema or XML DTD.
- Change the pages included in the metadata editor, except for the Item Description page, which must be included.
- Change the values provided in drop-down lists in the metadata editor.
- Change the validation rules associated with the content that can be provided in the metadata editor.
- Change the elements included in an existing metadata page, except for metadata elements that are required by ArcGIS software.
- Add a custom metadata element to a page and to the ArcGIS metadata format.
- Add a custom page to the metadata editor.

The ArcGIS Metadata Toolkit is not intended to be used for the following purposes.

- Change the manner in which ArcGIS software communicates with the metadata editor or an item’s metadata.
- Change the buttons that appear in the Description tab.
- Change the entire metadata editor to store content in a different XML format instead of storing content in the ArcGIS metadata format.

## Requirements[](#requirements)
The ArcGIS Pro Metadata Toolkit has the same requirements as the ArcGIS Pro SDK for .NET. The machine on which you develop a custom version of the ArcGIS Pro metadata editor must satisfy the requirements.
* [Requirements](https://github.com/Esri/arcgis-pro-sdk/wiki#requirements)

## Installing ArcGIS Pro Metadata Toolkit[](#installing-arcgis-pro-metadata-toolkit)
After the ArcGIS Pro SDE for .NET has been downloaded and installed, the ArcGIS Pro Metadata Toolkit can also be downloaded and installed from within Visual Studio.
* [Installing ArcGIS Pro SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade)
* Installing ArcGIS Pro Metadata Toolkit

## ArcGIS Pro Metadata Toolkit components[](#arcgis-pro-metadata-toolkit-components)
The following table summarizes the functionality of each .vsix file included in the SDK download:

| Name	| File	| Functionality	|
| ----- | -----	| -------------	|
|ArcGIS Pro Metadata Toolkit	| proapp-sdk-metadata-templates.vsix	| A collection of project templates to customize existing pages in the ArcGIS Pro metadata editor, or add a new custom page to the editor |

## ArcGIS Pro Metadata Toolkit templates[](#arcgis-pro-metadata-toolkit-templates)
Package: proapp-sdk-metadata-templates.vsix

ArcGIS Pro Metadata Toolkit provides the following project templates:

| C#	| VB	| Name	|
| ----- | -----	| -----	|
|	|	| ArcGIS Pro Custom Metadata Editor Source Project template |
|	|	| ArcGIS Pro New Metadata Editor Page Project template |