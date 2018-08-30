# Overview

The complete source code for the pages provided with the ArcGIS Pro metadata editor are included in this Visual Studio project template. 

While the code for the pages is the same as that provided in ArcGIS Pro, projects created from this template use a different namespace, and any pages you customize are compiled into a separate assembly. This allows pages that you customize to be used in the ArcGIS Pro metadata editor alongside pages provided with ArcGIS Pro with no conflict. 

The default namespace CustomMetadataEditor and default build target CustomMetadataEditor.dll are used; these should be changed to more appropriate names before any customizations are distributed. 

The CustomMetadataEditor project uses the following set of folders:
* Icons—The graphic icons used throughout the editor
* Pages—The WPF user controls that define the forms for editing metadata
* Properties—The string resources and code lists used in the editor
* Themes—The location of generic.xaml containing all the visual styles used in the project

## Compile and test the custom metadata editor without changes
The following steps are required to build and test the toolkit’s custom metadata pages.

1. Copy the contents CustomMetadataEditor Source folder for the appropriate version of Visual Studio to a suitable location.
2. Open the CustomMetadataEditor solution in Visual Studio.
3. Examine the project’s references in the Solution Explorer window. Add references to the files listed below by clicking the Project > Add Reference menu option. Use the Browse tab to browse to and select these files in the <ArcGIS Installation Location>\bin folder. As each reference is added, the warning symbol for that file will disappear in the Solution Explorer window.

    * ESRI.ArcGIS.ItemIndex.dll
    * ESRI.ArcGIS.MetadataEditor.dll
    * ESRI.ArcGIS.SearchCore.dll
    * WPFToolkit.dll

    If you have trouble adding a reference to the project, remove the existing broken reference and add the reference again.

4. Build the CustomMetadataEditor project. This creates a new CustomMetadataEditor.dll in the project’s bin folder.
5. Copy the CustomMetadataEditor.dll to the <ArcGIS Installation Location>\bin folder.
6. Copy the Custom Metadata Editor All Pages.cfg metadata style configuration file from the ArcGIS Metadata Toolkit 10.6\Examples\custom metadata styles folder to the <ArcGIS Installation Location>\Metadata\Config folder.
7. The Custom Metadata Editor All Pages.cfg metadata style uses the XML.xsl stylesheet provided with this toolkit for display. Copy this custom stylesheet from the ArcGIS Metadata Toolkit 10.6\Examples\custom display folder to <ArcGIS Installation Location>\Metadata\Stylesheets.
8. Start an ArcGIS for Desktop application such as ArcCatalog.
9. Open the application’s Options dialog box, for example, by clicking Customize > ArcCatalog Options.
10. Click the Metadata tab.
11. Choose the Custom Metadata Editor All Pages style in the drop-down list.
12. Click OK.
13. If the Description tab is active, click another tab and click the Description tab again to reload the ArcGIS metadata editor based on the new configuration.
14. View an item’s metadata in the Description Tab.
15. Click Edit. All pages provided with ArcGIS are present in the editor; the pages provided with ArcGIS for Desktop are replaced by the equivalent pages derived from the CustomMetadataEditor.dll.
16. _NEED TO ADD STEPS TO COVER CREATING THE CUSTOM METADATA EDITOR CONFIGURATION REPLACING THE FOLLOWING STEPS FROM BEFORE_ Provide a new name for the custom editor that will appear in the ArcGIS Pro Options dialog box
17. Reference sample files provided with the toolkit in the configuration (add these into the project as resources?)
* <ArcGIS Installation Location>\Metadata\Stylesheets—custom metadata XSLT stylesheet for display
* <ArcGIS Installation Location>\Metadata\Translator—custom translator configuration file for exporting metadata
* <ArcGIS Installation Location>\Metadata\Translator\Transforms—custom XSLT transformations for importing or exporting metadata

**NOTE:** When an update is provided for ArcGIS Pro, the add-in that provides the custom metadata editor must be recompiled against the new version of the _ESRI.ArcGIS.MetadataEditor.dll_. 


This document does not intend to provide a complete tutorial for modifying the pages in the ArcGIS metadata editor or detailed XAML programming instructions. 

Customizations should be made to the provided XAML pages and string resources as needed. 

It is not recommended to remove XAML pages from the Visual Studio project that will not be customized. There are many dependencies between different pages, subpages, and resources. If a page is removed but later you want to add the page back to the project, it may be difficult to reestablish the dependencies properly.  

Custom metadata editor pages should be accompanied by a custom metadata style configuration file that deploys those pages. When creating this custom metadata style, any pages included in the custom style that were not customized should be derived from the ArcGIS metadata editor assembly provided with ArcGIS for Desktop rather than the custom metadata editor assembly. This way, anyone using the custom style will be able to take advantage of fixes or enhancements to those pages that may be provided with ArcGIS for Desktop Service Packs.

Customizations should be provided by installing the add-in that was compiled. This adds the custom metadata editor as an option to ArcGIS Pro.


# Customizing the contents of a drop-down list

One of the most common customizations that would require you to change a page that has been provided with ArcGIS for Desktop involves changing the values included in a drop-down list. The following steps walk you through the process of changing a drop-down list’s values on an existing page in the ArcGIS metadata editor. 

In this example, the ArcGIS metadata editor’s Content page will be modified to add custom values to the Content Type drop-down list. The values that are currently included in the Content Type drop-down list are defined by ISO 19115 and are illustrated below. 

_IMAGE_

In the ISO 19115 metadata standard, the MD_CoverageDescription class defines general content for describing a raster dataset. That general content includes the Content Type codelist, which is used to describe the type of data stored in a raster dataset. MD_ImageDescription is a subclass of MD_CoverageDescription; it inherits the content defined by MD_CoverageDescription and adds content for describing a raster dataset’s cell values. 

Because the MD_CoverageDescription content appears in more than one place, the controls used to enter the content in the ArcGIS metadata editor are defined in their own XAML page: MD_CoverageDescriptionBase.xaml. Both the MD_CoverageDescription.xaml page and the MD_ImageDescription.xaml page reference the controls defined by the MD_CoverageDescriptionBase.xaml page. For example, the MD_CoverageDescription.xaml page references the controls like this:

```xml
<Grid Style="{DynamicResource EditorSubPageStyle}">
  <pages:MD_CoverageDescriptionBase/>
</Grid>
```

In turn, the ContentInformation.xaml page references the controls defined by the MD_CoverageDescription.xaml and MD_ImageDescription.xaml pages. When the project is compiled, the controls defined by the MD_CoverageDescriptionBase.xaml page are included in the editor in both the Coverage Description and Image Description sections.

_IMAGE_

To change the values in the Content Type drop-down list, the MD_CoverageDescriptionBase.xaml page must be modified. 

1. Open the CustomMetadataEditor solution in Visual Studio.
2. Using the Solution Explorer window, open the Pages folder. Double-click the MD_CoverageDescriptionBase.xaml page. 

_IMAGE_

3. When the page opens, a warning may appear telling you that there are inconsistent line endings within the file. Click Yes to use the Windows line ending format consistently in the file.

_IMAGE_

4. By default, when an XAML page opens, its display is split. You see both the Design pane and the XAML pane associated with the page. Click the Swap Panes button to put the XAML pane on top, and click the Collapse Pane button to hide the Design pane.

    If you are exploring the CustomMetadataEditor project’s pages, the Design pane can help you determine if you have found the XAML page you want to modify. However, all modifications to a page must be performed by directly editing its XAML definition. Edits should not be made using the Design pane. The custom controls built for the ArcGIS metadata editor are not created to work in the Design pane—warnings may appear only in the Design pane that do not appear elsewhere, and which don’t affect how the page operates once it has been compiled. When you know you have found the XAML page you want to edit, close the Design pane. You can optionally set Visual Studio to always open XAML pages as XML only; this way, you don’t have to hide the Design pane every time you open a page.

5. Comment out the existing codelist that is included in the list of resources available on the MD_CoverageDescriptionBase.xaml page. 

    ```xml
<UserControl.Resources>
  …
  <!-- <e:Codelists x:Key="MD_CoverageContentTypeCode" 
                    CodelistName="MD_CoverageContentTypeCode"/> -->
</UserControl.Resources>
```

    All drop-down lists in the ArcGIS metadata editor reference XML data resources that are compiled into ESRI.ArcGIS.MetadataEditor.dll. The custom e:Codelists resource on this XAML page associates a Key with the internal XML data and makes that information available to the controls on this page. When this internal resource is used, the text that appears in the drop-down list will change depending on the language of ArcGIS. 

    It is not possible to alter the internal XML data resources. You must comment out the internal resource and add a new resource that defines the values that will populate the custom drop-down list.

6. Create a new XmlDataProvider as a resource on the page. An XmlDataProvider must have a unique Key that identifies the resource. You may wish to copy the Key used by the commented-out e:Codelists resource to the new XmlDataProvider resource (highlighted in yellow below).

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

    The ComboBox control has an ItemsSource property that binds the control to a resource using its Key (also highlighted in yellow below). If you use a custom Key for your XmlDataProvider, change the properties of the ComboBox control so it will locate and use the correct resource to populate the drop-down list’s values. The key you would change to match your XmlDataProvider’s Key is highlighted yellow in the code below. This example assumes you will use the same key as the original resource.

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

7. In Windows Explorer, browse to the Toolkit’s Examples\custom metadata editor codelists folder. Open the Codelists_ArcGIS.xml file, for example, by dragging and dropping it onto Visual Studio. This file isn’t included in the Visual Studio project. 
8. In the Codelists_ArcGIS.xml file, search for the text that is the Key for the original, commented-out e:Codelists resource—in this case, MD_CoverageContentTypeCode. You will find a codelist group element where the value of its ID attribute matches the Key text.
9. Copy the MD_CoverageContentTypeCode codelist group element and the elements it contains from the Codelist_ArcGIS.xml file, and paste it into the new XmlDataProvider resource on the MD_CoverageDescriptionBase.xaml page inside the XData element; an abbreviated version of this XML data is shown below.

    It is very important for the root node of any XML data specified in an XAML page to have an xmlns attribute that sets the data’s XML namespace to an empty string; otherwise, the data inherits the System.Windows namespace and any XPath queries that attempt to select values from the XmlDataProvider will not work.

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" xmlns="">
      <code value="">Empty</code>
      <code value="001">Image</code>
      <code value="002">Thematic Classification</code>
      <code value="003">Physical Measurement</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

10. Close the Codelists_ArcGIS.xml file.
11. Add an XPath attribute to the XmlDataProvider element and set its value to “codelist/code”, as illustrated below. 

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" xmlns="">
      <code value="">Empty</code>
      <code value="001">Image</code>
      <code value="002">Thematic Classification</code>
      <code value="003">Physical Measurement</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

    This general XML data structure is used for all drop-down lists in the ArcGIS metadata editor. The text you see in the drop-down list when using the editor is the content stored within the copied XML code elements, for example, Empty or Physical Measurement. These are the values identified by the XmlDataProvider’s XPath property.

12. Configure the ComboBox control to use the new XmlDataProvider resource by adjusting its ItemsSource property. Remove the text “, Path=List” that follows the Source declaration (change is highlighted in yellow below) in the Binding.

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

13. Modify the XmlDataProvider’s codelist data to include your custom values. Be careful not to use any codes that are already being used by the ArcGIS metadata editor, even if they are not included in your base metadata style. Pick a unique set of code numbers that others are unlikely to use. The Empty option is an important characteristic of the drop-down lists used by the ArcGIS metadata editor; do not remove it from the list.

    In this example, a new value “101” with the text Predicted Surface is added to the drop-down list. This code could be used to describe raster datasets generated by Geostatistical Analyst tools, for example.

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
  <x:XData>
    <codelist id="MD_CoverageContentTypeCode" xmlns="">
      <code value="">Empty</code>
      <code value="001">Image</code>
      <code value="002">Thematic Classification</code>
      <code value="003">Physical Measurement</code>
      <code value="101">Predicted Surface</code>
    </codelist>
  </x:XData>
</XmlDataProvider>
```

    The Empty option clearly indicates that a value has not been selected in the list when you are looking at a page in the metadata editor. However, it also provides flexibility when editing metadata. The content stored in the metadata is the text in the value attribute; the Empty option has no text string to store in the item’s metadata. When the ArcGIS metadata editor saves changes to an item’s metadata, if there is no value to store, that element or attribute won’t be included in the item’s metadata. When the Empty option is selected in a drop-down list, the element associated with the ComboBox control will not be included in the item’s metadata. If the metadata previously included a value from this list, you can remove it later by selecting the Empty option and saving that change.

14. Save the changes that have been made to the MD_CoverageDescriptionBase.xaml page.
15. Build the CustomMetadataEditor project. This creates a bin folder containing the new CustomMetadataEditor.dll. Make sure there are no errors that prevent the project from building successfully. 
16. Copy the CustomMetadataEditor.dll to the <ArcGIS Installation Location>\bin folder.
17. Create a custom metadata style. In the <ArcGIS Installation Location>\Metadata\Config folder, make a copy of the configuration file for the metadata style you would normally use. For example, copy the ISO 19139 Metadata Implementation Specification.cfg file, and give the copied file an appropriate name such as ISO 19139 Metadata Implementation Specification Custom Codelist; this is how the metadata style will appear in the Metadata Style drop-down list in the Options dialog box. 
18. Edit the custom metadata style configuration file to replace Content page provided with ArcGIS for Desktop with the custom version of the Content page included in the CustomMetadataEditor.dll. Search for the text Pages.ContentInformation. You will find the following line in the file:

    ```xml
<page class="ESRI.ArcGIS.Metadata.Editor.Pages.ContentInformation">
```

    Change the class attribute’s text from ESRI.ArcGIS.Metadata.Editor to CustomMetadataEditor. You do not need to provide the assembly name that provides this custom page at the end of the class name.

    ```xml
<page class="CustomMetadataEditor.Pages.ContentInformation,CustomMetadataEditor">
```

    With this change, all pages in the metadata editor are derived from the ESRI.ArcGIS.MetadataEditor.dll that is provided with ArcGIS for Desktop, except the custom Content page. 

19. Save the changes that have been made to the ISO 19139 Metadata Implementation Specification Custom Codelist.cfg file and close the file. 
20. Start an ArcGIS for Desktop application such as ArcCatalog.
21. Open the application’s Options dialog box, for example, by clicking Customize > ArcCatalog Options.
22. Click the Metadata tab.
23. Choose the custom metadata style in the drop-down list, for example, ISO 19139 Metadata Implementation Specification Custom Codelist.

_IMAGE_

24. Click OK.
25. View an item’s metadata in the Description Tab. 
    If the ArcGIS for Desktop application was already running and the Description tab was active, click another tab and click the Description tab again to reload the ArcGIS metadata editor based on the new metadata style’s configuration.
26. Click Edit. 
    All pages typically associated with the base metadata style are present in the editor.
27. Click the Resource > Content page. 
28. If the item’s metadata already includes a Coverage Description or an Image Description section, click that section’s heading to expand it; otherwise, click to add a New Coverage Description or a New Image Description section.
29. Click the Content Type drop-down list. Select the custom value in this list. 

_IMAGE_

30. Click Save. 
31. Locate the content information section in the metadata display. For example, click in the metadata display, and press Ctrl+F. The Find dialog box for the browser control appears. Start typing either coverage description or image description; the display will immediately change so you can see the text you have typed in to the Find dialog box. The custom code that was stored in the metadata is displayed as is.

_IMAGE_

    The metadata display shows the actual code stored in the metadata because the display hasn’t been updated to display an appropriate phrase when the new code occurs in the metadata. You can customize the metadata display to show the same phrase for the custom code that you see in the metadata editor’s drop-down list. 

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

If someone else has determined what the codelist customizations should be and the changes are more extensive than those described in this example, you can configure the XmlDataProvider to reference an external XML file that defines the codelist values without having to copy the entire codelist into the XAML page. This helps the programmer focus on changes to the page without being inundated by XML data. The next set of steps will illustrate how to make this change. 

38. Stop any ArcGIS for Desktop applications that are running.
39. In Visual Studio, right-click the CustomMetadataEditor project, point to Add, then click New Folder. Give the new folder an appropriate name, such as Codelists.

_IMAGE_

40. In Windows Explorer, browse to the Toolkit’s Examples\custom metadata editor codelists folder. Copy the Codelists_ArcGIS.xml file. Paste it into the CustomMetadataEditor project’s Codelists folder.
41. In Visual Studio, right-click the Codelists folder, point to Add, then click Existing Item. The Add Existing Item dialog box appears.
42. Browse to the project’s Codelists folder. Change the filter to show all the XML files in the folder and double-click the Codelists_ArcGIS.xml file. 

_IMAGE_

43. On the MD_CoverageDescriptionBase.xaml page, locate the XmlDataProvider with the Key MD_CoverageContentTypeCode that was created and modified in the steps above. 
44. Add a Source attribute to the XmlDataProvider element. Its value should provide a relative path from the MD_CoverageDescriptionBase.xaml page to the Codelists_ArcGIS.xml file, as illustrated below. 

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="..\Codelists\Codelists_ArcGIS.xml"
                 XPath="codelist/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
```

45. Modify the XmlDataProvider element’s XPath attribute value to locate and use the appropriate codelist in the Codelists_ArcGIS.xml file. Since many codelists are defined in the file, the XPath must identify the correct codelist using its ID attribute, as illustrated below.

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="..\Codelists\Codelists_ArcGIS.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True">
```

46. Open the Codelists_ArcGIS.xml file in Visual Studio.
47. Copy the custom codelist value from the MD_CoverageDescriptionBase.xaml page to the MD_CoverageContentTypeCode codelist in the Codelists_ArcGIS.xml file included in the Visual Studio project. Below is an abbreviated version of the resulting codelist content.

    ```xml
<codelist id="MD_CoverageContentTypeCode">
  <code value="">Empty</code>
  <code value="001">Image</code>
  <code value="002">Thematic Classification</code>
  <code value="003">Physical Measurement</code>
  <code value="101">Predicted Surface</code>
</codelist>
```

48. Save the changes that have been made to the Codelists_ArcGIS.xml file and close the file.
49. In the MD_CoverageDescriptionBase.xaml page, delete the x:XData element and all of its content from the XmlDataProvider. You can optionally leave the closing XmlDataProvider tag in place, or remove it and close the opening XmlDataProvider tag as illustrated below (highlighted in yellow).

    ```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="..\Codelists\Codelists_ArcGIS.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True"/>
```

50. Save the changes that have been made to the MD_CoverageDescriptionBase.xaml page.
51. Build the CustomMetadataEditor project. Make sure there are no errors that prevent the project from building successfully. 
52. Copy the CustomMetadataEditor.dll to the <ArcGIS Installation Location>\bin folder.
53. Start an ArcGIS for Desktop application such as ArcCatalog.
54. View an item’s metadata in the Description Tab.
55. Click Edit. 
56. Click the Resource > Content page. 
57. If the item’s metadata already includes a Coverage Description or an Image Description section, click that section’s heading to expand it; otherwise, click to add a New Coverage Description or a New Image Description section.
58. Click the Content Type drop-down list. The same values are available in the drop-down list now as when the custom codelist was directly included in the XAML page. 
59. Click Exit. 

With this method of referencing an XML file, the contents of the Codelists_ArcGIS.xml file are compiled into the CustomMetadataEditor.dll. Sharing your changes with others continues to require distributing the CustomMetadataEditor.dll, the custom metadata style configuration file, and the custom codelist.xslt file. If you must change the values included in the drop-down list at a later time, the CustomMetadataEditor.dll must be recompiled to include the changes, then the new DLL and an updated codelist.xslt file must be provided to the people with whom you shared your customizations. 

If more flexibility is needed, you can set the XmlDataProvider to reference an external XML file. Instead of providing a relative path to a file included in the Visual Studio project, provide an absolute location that can be used to locate the codelist definition file from anywhere in your organization at any time. For example, the following path could be used to access the XML file in a shared folder on the network. 

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="\\networkServer\metadataEditor\Codelists_ArcGIS.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True"/>
```

Or, a URL can be used to access the XML file from a Web server. 

```xml
<XmlDataProvider x:Key="MD_CoverageContentTypeCode" 
                 Source="http://server/metadataEditor/Codelists_ArcGIS.xml"
                 XPath=".//codelist[@id='MD_CoverageContentTypeCode']/code"
                 IsAsynchronous= "False"
                 IsInitialLoadEnabled= "True"/>
```

Because the XML file is external to the CustomMetadataEditor.dll, each time someone uses the customized drop-down list in the metadata editor, the XML file must be queried for the appropriate values. Changes that are made to the codelist XML file are immediately available to the ArcGIS metadata editor. You don’t have to rebuild and redistribute the CustomMetadataEditor.dll each time a codelist value changes. However, be aware that network or server problems could cause the XML file to be unavailable; if this happens, the drop-down list will appear empty in the metadata editor. 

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
