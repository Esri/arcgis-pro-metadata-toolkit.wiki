One of the most common customizations that requires you to change a metadata editor page involves changing the values included in a drop-down list. The following steps walk you through the process of changing a drop-down list’s values on an existing page in the ArcGIS metadata editor. 

**In this topic:**
- [Understanding what page to change](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-values-in-a-list#Understanding-what-page-to-change)
- [Update the metadata editor page](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-values-in-a-list#Update-the-metadata-editor-page)
- [Reference an external file that defines codelist values](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Change-the-values-in-a-list#Reference-an-external-file-that-defines-codelist-values)

## Understanding what page to change

In this example, the ArcGIS metadata editor’s Content page will be modified to add custom values to the Content Type drop-down list. The values that are currently included in the Content Type drop-down list are defined by ISO 19115 and are illustrated below. 

!["Content Type dropdown list"](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_installed.png "Content Type dropdown list")

In the ISO 19115 metadata standard, the MD_CoverageDescription class defines general content for describing a raster dataset. That general content includes the Content Type codelist, which is used to describe the type of data stored in a raster dataset. MD_ImageDescription is a subclass of MD_CoverageDescription; it inherits the content defined by MD_CoverageDescription and adds content for describing a raster dataset’s cell values. 

Because the MD_CoverageDescription content appears in more than one place, the controls used to enter the content in the ArcGIS metadata editor are defined in their own XAML page: MD_CoverageDescriptionBase.xaml. Both the MD_CoverageDescription.xaml page and the MD_ImageDescription.xaml page reference the controls defined by the MD_CoverageDescriptionBase.xaml page. For example, the MD_CoverageDescription.xaml page references the controls like this:

```xml
<Grid Style="{DynamicResource EditorSubPageStyle}">
  <pages:MD_CoverageDescriptionBase/>
</Grid>
```

In turn, the ContentInformation.xaml page references the controls defined by the MD_CoverageDescription.xaml and MD_ImageDescription.xaml pages. When the project is compiled, the controls defined by the MD_CoverageDescriptionBase.xaml page are included in the editor in both the Coverage Description and Image Description sections.

![CoverageDescriptionBase Referenced](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_installed_referenced.png "CoverageDescriptionBase Referenced")

To change the values in the Content Type drop-down list, the MD_CoverageDescriptionBase.xaml page must be modified. 

## Update the metadata editor page

1. Open the Visual Studio project created when you [built your first metadata editor add-in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). 
2. In the Solution Explorer window, open the Pages folder and double-click the MD_CoverageDescriptionBase.xaml page to open it. 
_NOTE: The file name is spelled incorrectly in the Visual Studio project as MD_ConverageDescriptionBase.xaml, but will be referred to by the correct name throughout this topic._

![Open Page](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_open_page.png "Open Page")

3. By default, when an XAML page opens, its display is split. You see both the Design pane and the XAML pane associated with the page. Click the Swap Panes button to put the XAML pane on top, and click the Collapse Pane button to hide the Design pane.

    If you are exploring the CustomMetadataEditor project’s pages, the Design pane can help you determine if you have found the XAML page you want to modify. However, all modifications to a page must be performed by directly editing its XAML definition. Edits should not be made using the Design pane. The custom controls built for the ArcGIS metadata editor are not created to work in the Design pane—warnings may appear only in the Design pane that do not appear elsewhere, and which don’t affect how the page operates once it has been compiled. When you know you have found the XAML page you want to edit, close the Design pane. You can optionally set Visual Studio to always open XAML pages as XML only; this way, you don’t have to hide the Design pane every time you open a page.

4. Comment out the existing codelist that is included in the list of resources available on the MD_CoverageDescriptionBase.xaml page. 

```xml
<UserControl.Resources>
  …
  <!-- <e:Codelists x:Key="MD_CoverageContentTypeCode" 
                    CodelistName="MD_CoverageContentTypeCode"/> -->
</UserControl.Resources>
```

All drop-down lists in the ArcGIS metadata editor reference XML data resources that are compiled into ArcGIS.Desktop.Metadata.dll. The custom e:Codelists resource on this XAML page associates a Key with the internal XML data and makes that information available to the controls on this page. When this internal resource is used, the text that appears in the drop-down list will change depending on the language of ArcGIS Pro. 

It is not possible to alter the internal XML data resources. You must comment out the internal resource and add a new resource defining the values that will populate the custom drop-down list.

5. Create a new XmlDataProvider as a resource on the page. An XmlDataProvider must have a unique Key that identifies the resource. You may wish to copy the Key used by the commented-out e:Codelists resource to the new XmlDataProvider resource. The key MD_CoverageContentTypeCode is used below.

```xml
<UserControl.Resources>
  …
  <!-- <e:Codelists x:Key="MD_CoverageContentTypeCode" 
                    CodelistName="MD_CoverageContentTypeCode"/> -->
  <XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                   IsAsynchronous= "False"
                   IsInitialLoadEnabled= "True">
    <x:XData>
    </x:XData>
  </XmlDataProvider>

</UserControl.Resources>
```

6. The ComboBox control has an ItemsSource property that binds the control to a resource using its Key. If you use a custom Key for your XmlDataProvider, change the properties of the ComboBox control so the correct resource is used to populate the drop-down list. This example uses the same key as the original resource (MD_CoverageContentTypeCode).

```xml
<Grid Style="{DynamicResource EditorFrontPageStyle}">
  <StackPanel>
    …
    <ComboBox …
        ItemsSource="{Binding Source={StaticResource 
                              MD_CoverageContentTypeCode}, Path=List}"
        …
    </ComboBox> 
  </StackPanel>
</Grid>
```

7. The original, commented-out e:Codelists resource with the MD_CoverageContentTypeCode key is associated with the following data. 

```
<codelist id="MD_CoverageContentTypeCode" source="ISO19115" xmlns="">
  <code value="" source="ArcGIS">Empty</code>
  <code value="001" source="ISO19115" stdvalue="image">Image</code>
  <code value="002" source="ISO19115" stdvalue="thematicClassification">Thematic Classification</code>
  <code value="003" source="ISO19115" stdvalue="physicalMeasurement">Physical Measurement</code>
</codelist>
```

Paste this XML data into the new XmlDataProvider resource created in step 5 that was added to the MD_CoverageDescriptionBase.xaml page. Add it inside the XData element.

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" source="ISO19115" xmlns="">
      <code value="" source="ArcGIS">Empty</code>
      <code value="001" source="ISO19115" stdvalue="image">Image</code>
      <code value="002" source="ISO19115" stdvalue="thematicClassification">Thematic Classification</code>
      <code value="003" source="ISO19115" stdvalue="physicalMeasurement">Physical Measurement</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

It is very important for the root node of any XML data specified in a XAML page to have an xmlns attribute that sets the data’s XML namespace to an empty string; otherwise, the data inherits the System.Windows namespace and any XPath queries that attempt to select values from the XmlDataProvider will not work.

8. Add an XPath attribute to the XmlDataProvider element and set its value to “codelist/code”, as illustrated below. This selects values from the XML data to show in the drop-down list such as "Empty" and "Physical Measurement".

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" source="ISO19115" xmlns="">
      <code value="" source="ArcGIS">Empty</code>
      <code value="001" source="ISO19115" stdvalue="image">Image</code>
      <code value="002" source="ISO19115" stdvalue="thematicClassification">Thematic Classification</code>
      <code value="003" source="ISO19115" stdvalue="physicalMeasurement">Physical Measurement</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

This general XML data structure is used for all drop-down lists in the ArcGIS metadata editor. 

9. Configure the ComboBox control to use the new XmlDataProvider resource by adjusting its ItemsSource property. The initial Source declaration is illustrated below:

```xml
      ItemsSource="{Binding Source={StaticResource MD_CoverageContentTypeCode}, Path=List}"
```

Remove the text “, Path=List” that follows the Source declaration in the Binding.

```xml
<Grid Style="{DynamicResource EditorFrontPageStyle}">
 <StackPanel>
   …
   <ComboBox …
     v:Nav.AnchorName="ContentTypCd,contentTyp/ContentTypCd"
     ToolTip="{x:Static 
               r:Definitions.MD_CoverageDescription_contentType}"
     ItemsSource="{Binding Source={StaticResource 
                           MD_CoverageContentTypeCode}}"
     DisplayMemberPath="."
     SelectedValuePath="@value">

       <ComboBox.SelectedValue>
         <e:MetadataBinding XPath="contentTyp/ContentTypCd/@value"/>
       </ComboBox.SelectedValue>

   </ComboBox> 
 </StackPanel>
</Grid>
```

The ComboBox control has a SelectedValuePath attribute; it selects the value attribute from the current context in the XML data. The XmlDataProvider’s XPath attribute sets the current context to the code element. With the SelectedValuePath property set to @value, when an option is chosen in a drop-down list, the value that is actually selected is the value in the codelist/code/@value attribute. Therefore, if you select Physical Measurement in the drop-down list, the content 002 is stored in the metadata. 

10. Modify the XmlDataProvider’s codelist data to include your custom values. Be careful not to use any codes that are already being used by the ArcGIS metadata editor, even if they are not included in your base metadata style. Pick a unique set of code numbers that others are unlikely to use. The Empty option is an important characteristic of the drop-down lists used by the ArcGIS metadata editor; do not remove it from the list.

In this example, a new value “101” with the text "Predicted Surface" is added to the drop-down list. This code could be used to describe raster datasets generated by Geostatistical Analyst tools, for example.

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" source="ISO19115" xmlns="">
      <code value="" source="ArcGIS">Empty</code>
      <code value="001" source="ISO19115" stdvalue="image">Image</code>
      <code value="002" source="ISO19115" stdvalue="thematicClassification">Thematic Classification</code>
      <code value="003" source="ISO19115" stdvalue="physicalMeasurement">Physical Measurement</code>
      <code value="101" source="Custom" stdvalue="predictedSurface">Predicted Surface</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

The Empty option clearly indicates that a value has not been selected in the list when you are looking at a page in the metadata editor. However, it also provides flexibility when editing metadata. The content stored in the metadata is the text in the value attribute; the Empty option has no text string to store in the item’s metadata. When the ArcGIS metadata editor saves changes to an item’s metadata, if there is no value to store, that element or attribute won’t be included in the item’s metadata. When the Empty option is selected in a drop-down list, the element associated with the ComboBox control will not be included in the item’s metadata. If the metadata previously included a value from this list, you can remove it later by selecting the Empty option and saving that change.

11. Save the changes that have been made to the MD_CoverageDescriptionBase.xaml page.
12. Open the Config.daml page. By default, as described in [Build your first ArcGIS Pro metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in), the custom metadata editor will include all pages required to create metadata that complies with the ISO 19115/19139 metadata standards. All pages in the custom editor will be derived from the custom metadata editor add-in. Make sure the Content page that was modified above is included in the editor so you can see your customizations:

```xml
<page class="CustomMetadataEditor1.Pages.MTK_ContentInformation">
```

13. As described in [Build your first ArcGIS Pro metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in), build the CustomMetadataEditor project. Make sure there are no errors that prevent the project from building successfully. An .esriAddinX file is created and automatically added to ArcGIS Pro.  

14. Start ArcGIS Pro and set the application to use the custom metadata style provided by the add-in you just built. Click Settings on the Start Page and click Options. In the Options dialog box, click the Metadata tab. Click the custom metadata style in the drop-down list, for example, "CustomMetadataEditor1 Metadata Toolkit Editor", then click OK.

15. Open a project and open a Catalog view. Or, create a new Catalog project using the option in the Blank Templates list. Make sure the Details panel is open in the active Catalog view so you can see an item's metadata.
16. Click Project in the Catalog view's Contents pane to edit the project's metadata. Or, browse to and select another item in the Catalog view to edit its metadata instead. On the Catalog tab on the ribbon, in the Metadata group, click Edit. The Metadata view opens. All pages typically associated with the ISO 19139 metadata style are present in the editor.
17. In the Metadata view's Contents pane, under the Resource section heading, click the Content page. 
18. Click New Coverage Description. Click the Content Type drop-down list. You can see the custom entry added to the drop-down list. Select the custom value in this list.

![Custom Value In List](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_custom.png "Custom Value In List")

19. Close the Coverage Description section that was added to the page. Click New Image Description, then examine its Content Type drop-down list. The custom entry appears in this drop-down list as well.

20. On the Metadata tab on the ribbon, in the Manage Metadata group, click Save. Close the Metadata view. The Contents view will be active again. 
21. Click Project in the Contents pane to see the project's metadata, or browse to and select the item whose metadata was edited if it is no longer selected in the Catalog view. In the item's metadata display, scroll down to find the custom Content Type value that was entered. Or, press Ctrl-F and type the phrase "type of information" to locate the custom value in the metadata display. The custom value stored in the metadata, "101", is displayed in the item's metadata as-is. 

![Custom Value In Display](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_custom_displayed.png "Custom Value In Display") 

The XSLT that is used to display metadata uses different resources than the metadata editor. It must be customized separately to display a phrase like the one shown in the metadata editor in place of the coded value.

Learn how to [Customize the metadata display](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display)

## Reference an external file that defines codelist values

If someone has determined what metadata codelists should have what values and the changes are more extensive than those described in the above example, you can configure an XmlDataProvider on your metadata editor page to reference an external XML file that defines the codelist values.  

1. Create a new file such as custom_codelist.xml on a local disk such as C:\test. 
2. Open the file in Visual Studio or an XML editing application and copy the content below into the file. Save the changes and close the file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<codelists>
  <codelist id="MD_CoverageContentTypeCode" source="ISO19115" xmlns="">
    <code value="" source="ArcGIS">Empty</code>
    <code value="001" source="ISO19115" stdvalue="image">Image</code>
    <code value="002" source="ISO19115" stdvalue="thematicClassification">Thematic Classification</code>
    <code value="003" source="ISO19115" stdvalue="physicalMeasurement">Physical Measurement</code>
    <code value="101" source="ISO19115" stdvalue="predictedSurface">Predicted Surface</code>
    <code value="102" source="ISO19115" stdvalue="heatMap">Heat Map</code>
  </codelist>
</codelists>
```

3. Open the MD_CoverageDescriptionBase.xaml file in your CustomMetadataEditor Visual Studio project.
4. In the UserControl.Resources section of the page, locate the XmlDataProvider with the Key MD_CoverageContentTypeCode that was created and modified in the steps above. 
5. Add a Source attribute to the XmlDataProvider element. Its value should provide the path to the file, as illustrated below. 

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="C:\test\custom_codelist.xml"
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
```

6. Modify the XmlDataProvider element’s XPath attribute value to locate and use the appropriate codelist in the custom_codelist.xml file. Since many codelists could be defined in the same file, an XPath will be used that identifies the correct codelist using its ID attribute, as illustrated below.

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="C:\test\custom_codelist.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
```

7. In the MD_CoverageDescriptionBase.xaml page, delete the x:XData element and all of its content from the XmlDataProvider. 

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="..\Codelists\Codelists_ArcGIS.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
</XmlDataProvider>
```

8. Save the changes that have been made to the MD_CoverageDescriptionBase.xaml page.
9. Build the CustomMetadataEditor project. Make sure there are no errors that prevent the project from building successfully. 

10. Start ArcGIS Pro and set the application to use the custom metadata style provided by the add-in you just built. 
11. Open a project and open a Catalog view. Make sure the Details panel is open.
12. Click Project in the Catalog view's Contents pane to edit the project's metadata. 
13. In the Metadata view's Contents pane, under the Resource section heading, click the Content page. 
14. Expand an existing Coverage Description or Image Description section that has already been added to the page. Or, click New Coverage Description or New Image Description.
15. Click the Content Type drop-down list. You can see both custom entries that have been added to the drop-down list in addition to the original four values. They appear in both the Coverage Description and Image Description sections.

![Custom Values From File](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/change_values_custom2.png "Custom Values From File")

The custom codelist XML file can be stored in a shared folder on the network and referenced using a UNC path, using a mounted drive that is consistently available across the organization. If the file can be made available from an internal Web server, the file can also be accessed from a URL. 

Accessing an external file is a very flexible option. Changes that are made to the codelist XML file are immediately available to the ArcGIS metadata editor. You don’t have to rebuild and redistribute the custom metadata toolkit add-in when you need to change a codelist value. However, network or server problems could cause the XML file to be unavailable; if this happens, the drop-down list will appear empty in the metadata editor. Also, each time someone uses the customized drop-down list in the metadata editor, the XML file must be queried for the appropriate values. If many people are editing metadata at the same time, this could be problematic. Also, the file would not be accessible for people working in a disconnected environment.

Alternatively, you can compile the custom codelist XML file into the custom metadata editor add-in. When it is included the custom metadata toolkit add-in, you must rebuild the add-in to change the values in a drop-down list, and redistribute the add-in to your organization. It depends how frequently the codelist values and the add-in are expected to change, and how easy it is to distribute updates which solution might be better for your organization. 

To include the codelist XML file in the add-in, follow the steps below.

16. Right-click the CustomMetadataEditor project, point to Add, then click New Folder. Give the new folder an appropriate name, such as Codelists.
17. In Windows Explorer, browse to the location where you stored the file created in step 1 such as C:\test, and copy the custom_codelist.xml file.
18. Browse to the new Codelists folder in the Visual Studio project's directory, and paste the file.
19. In Visual Studio, right-click the Codelists folder, point to Add, then click Existing Item. The Add Existing Item dialog box appears.
20. Browse to the project’s Codelists folder. Change the filter to show all files in the folder and double-click the custom_codelists.xml file.
21. Update the XmlDataProvider's a Source attribute to use a relative path from the MD_CoverageDescriptionBase.xaml page to the custom_codelists.xml file within the Visual Studio project, as illustrated below.

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="..\Codelists\custom_codelists.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
</XmlDataProvider>
```

22. Delete or rename your local copy of the codelists file, then build and test the add-in again to see there are no changes in how the metadata editor presents it custom values.

If you pursue this method of customizing a codelist’s values, consider changing the metadata style to refer to a set of metadata display stylesheets that are also available from the same central location. This way, if changes are made to the central codelist definition XML file, you can immediately update the central codelist.xslt file to recognize the new codelist values. No new DLLs or resource files must be distributed to the people with whom you have shared your customizations. However, as with the metadata editor, if network or server problems arise, the metadata display will either appear blank in ArcGIS for Desktop, or you will see an error message. 

Some caution is required when referencing external XML files that define codelist values. Any namespaces used in the external XML file must also be referenced in the XAML page before the XML data can be queried successfully. Also, any XML Schema files referenced within the XML file must be accessed and used successfully by Microsoft .NET Framework before the ArcGIS metadata editor can query the XML data it defines. Even though a file and the XML Schemas it references operate successfully in another XML software package, there is no guarantee they will also operate successfully in .NET Framework. Each XML parser has different tolerances for warnings and errors that may be encountered. 

For example, attempts to use some online XML files associated with the ANZLIC profile of ISO 19115 that define custom codelists will be unsuccessful. These files explicitly reference a collection of online XML Schemas that define the format of the codelist file itself. When the CustomMetadataEditor project is compiled, these XML Schemas are accessed to validate the custom codelist file. .NET Framework detects various problems with those XML Schemas reported in the build’s list of warnings. As a result, the custom codelist XML file’s contents can’t be queried, and the drop-down list can’t be populated with any values. When these codelist definition files are saved locally and the XML Schema references are removed, the files can be used successfully. 

If an external XML file incorporates namespaces, an XmlNamespaceMappingCollection must be added to the XAML page’s resources to declare the external XML file’s namespaces. Also, the collection’s Key must be referenced by the XmlDataProvider. Once this has been accomplished, the XmlDataProvider’s XPath attribute can include namespaces that are used in the external XML file. 

```xml
<XmlNamespaceMappingCollection x:Key="nsMapping"> 
  <XmlNamespaceMapping Uri="http://www.isotc211.org/2005/gmx" Prefix="gmx">
  <XmlNamespaceMapping Uri="http://www.opengis.net/gml" Prefix="gml">
</XmlNamespaceMappingCollection>

<XmlDataProvider x:Key="MD_ScopeCode" 
                 Source="http://server/metadataEditor/GAScopeCodeList.xml"
                 XmlNamespaceManager="{StaticResource nsMapping}" 
                 XPath=".//gmx:CodeListDictionary[@gml:id = 'MD_ScopeCode']/gmx:codeEntry//gml:identifier"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True"/>
```

ISO 19139-format codelist definition files would not typically include a value that corresponds to the Empty option provided in the ArcGIS metadata editor’s drop-down lists. If a control references a file like this as its source, once a value has been selected from the list, you can only change that value to another value in the list—you may never be able to remove the element or its value from an item’s metadata. 

These types of codelists generally provide codes such as thematicClassification, instead of a numeric-based code such as 002, and do not provide a separate phrase that would be more suitable for display. The ComboBox control should be set to store the same value in the item’s metadata as it displays in the drop-down list. Set the SelectedValuePath parameter to reference the same values as the XmlDataProvider’s list by providing the value “.” (highlighted in yellow below). 

```xml
<ComboBox …
     ItemsSource="{Binding Source={StaticResource MD_ScopeCode}}"
     DisplayMemberPath="."
     SelectedValuePath=".">
```

Overall, the easiest approach may be to produce a version of the codelist definition XML file that follows the internal codelist format used by ArcGIS that includes the Empty codelist value.

**Note:** These customizations have not addressed customizing the exporter used to transform the item’s ArcGIS metadata into a standard metadata XML format to recognize and handle the custom codelist values appropriately. If the exporter is not customized to recognize the new values and the item’s metadata is exported to a standard format, any elements that contain custom values will not be included in the standard-format XML document that is produced.
