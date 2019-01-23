The following instructions outline how you would create a custom metadata editor page from scratch.

1. Open the Visual Studio project created when you [built your first metadata editor add-in](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in). 
2. In the Solution Explorer window, open the Pages folder and double-click CustomPage.xaml page to open it.
3. Expand the CustomPage in the Solution Explorer window, then open the CustomPage.xaml.cs file containing the C# code associated with the new page as well. 

    At the bottom of the list of declarations, lines are already present referencing the ArcGIS Pro metadata editor's namespaces, using ArcGIS.Desktop.Metadata and using ArcGIS.Desktop.Metadata.Editor.Pages.

```csharp
using ArcGIS.Desktop.Metadata;
using ArcGIS.Desktop.Metadata.Editor.Pages;
```

4. The custom page is already set up to inherit from the EditorPage class in the ArcGIS Pro Metadata.Editor assembly by using the public partial class declaration of EditorPage. 

```csharp
namespace CustomMetadataEditor1
{
  /// <summary>
  /// Interaction logic for CustomPage.xaml
  /// </summary>
  public partial class CustomPage : EditorPage
  {
      InitializeComponent();
  }
}
```

5. Open the CustomMetadataEditor1 project’s properties and click the Resources tab. 
    In the toolbar at the top of the Resource Designer, see that the resource view is set to Strings and that the Access Modifier for these resources is already set to Public. All labels that appear on all pages in the metadata editor are already available as resources in this project. Various string resources are required for the custom page, and will be referenced from this string resources table. 

6. A string resource is needed to provide a name for the custom page that appears in the metadata editor's Contents pane. These strings should be short to minimize the default width needed for the Contents pane when it is used with the Metadata editor view. Scroll to the bottom of the string resources table. In the last row of the table, marked with an asterisk (*), click in the Name column. Replace the default text "String1" with "CUSTOM_PAGE_NAME". Click in the Value column, and type the phrase "Process Tracking", then press Enter.

7. A metadata editor page also needs a title that appears at the top of the Metadata editor view. This string can be longer and more descriptive. Repeat the process above to add another string resource named "CUSTOM_PAGE_TITLE" with the value "Internal Process Tracking Information". Save your changes.

![Custom String Resources](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/blob/gh-pages/images/custom_page_string_resources.png "Custom String Resources")

8. In the CustomPage.xaml.cs file, define the page’s SidebarLabel property; it will return the string for the page’s entry in the Metadata editor view’s Contents pane. This property will reference the CUSTOM_PANE_NAME string resource that was just added to the project by specifying Properties.Resources.CUSTOM_PANE_NAME. 

```csharp
namespace CustomMetadataEditor1
{
  internal class CustomPageLabel : ISidebarLabel
  {
      string ISidebarLabel.SidebarLabel
      {
          get { return CustomPageLabel.SidebarLabel; }
      }

      public static string SidebarLabel
      {
          get { return Properties.Resources.CUSTOM_PAGE_NAME; }
      }
  }

  /// <summary>
  /// Interaction logic for CustomPage.xaml
  /// </summary>
  public partial class CustomPage : EditorPage
  {
    public CustomPage()
    {
      InitializeComponent();
    }
    public override string SidebarLabel
    {
      get { return CustomPageLabel.SidebarLabel; }
    }
  }
}
```

9. Save your changes, and close the CustomPage.xaml.cs file.
10. In the open CustomPage.xaml file, maximize the XAML pane associated with this page.
    This custom page has a root element that declares the control to be an EditorPage, with the appropriate namespaces and event handlers as illustrated below. Any ArcGIS Pro metadata editor namespaces must include its assembly. If a control provided by the WPF Toolkit is used on a page, the appropriate namespace must also be provided. All contents in this file are case-sensitive. When declaring the page’s class and its properties, make sure the namespace matches the assembly namespace and the class name matches the class name as declared in the CustomPage.xaml.cs file.
    To the end of the declarations, add the following: Loaded="FillXml". The final declarations are illustrated below.

```xml
<p:EditorPage x:Class="CustomMetadataEditor1.Pages.CustomPage"
     xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" 
     xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" 
     xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
     xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
     xmlns:local="clr-namespace:CustomMetadataEditor1.Pages"
     xmlns:r="clr-namespace:CustomPageNS.Properties" 
     xmlns:p="clr-namespace:ArcGIS.Desktop.Metadata.Editor.Pages;assembly=ArcGIS.Desktop.Metadata"
     xmlns:extensions="clr-namespace:ArcGIS.Desktop.Extensions;assembly=ArcGIS.Desktop.Extensions"
     mc:Ignorable="d"
     d:DesignHeight="450" d:DesignWidth="800" 
     Loaded="FillXml"> 

</p:EditorPage>
```

11. A page in the ArcGIS Pro metadata editor is fundamentally a UserControl. Controls added to a XAML page must bind to specific XML elements; those elements must exist in the metadata XML document for the page to work. An ArcGIS metadata editor page must have a resource that provides an XML fragment to which the controls can bind. The XML elements in the fragment will be added to the item's metadata if they don’t already exist. 

    The way XAML forms typically work, if content isn’t provided when the page is used or if the content provided isn’t saved, the XML elements that were added by the XML fragment will remain saved in the document without any content. This is a problem for metadata documents, which have strict validation rules. The presence of an optional element can trigger validation rules that require additional information. Also, empty elements are considered errors when metadata is validated with an XML schema. A metadata XML document can’t include empty XML elements. Therefore, the ArcGIS Pro metadata editor always ensures that any empty XML elements are removed before the metadata is saved. 

The XmlDataProvider resource illustrated below provides the XML fragment that will be added to the item's metadata to support the controls that will be added to the page. This XmlDataProvider must be added to the existing UserControl.Resources section for the custom page within the ResourceDictionary. The XmlDataProvider has the unique Key "CustomXmlRecord1". 

```xml
<p:EditorPage … >
  <UserControl.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
        <extensions:DesignOnlyResourceDictionary Source="pack://application:,,,/ArcGIS.Desktop.Framework;component\Themes\Default.xaml"/>
    </ResourceDictionary.MergedDictionaries>

    <XmlDataProvider x:Key="CustomXmlRecord1" XPath="/"
                     IsAsynchronous= "False"
                     IsInitialLoadEnabled= "True">
      <x:XData>
        <ANY xmlns="">
          <metadata>
            <myData>
              <trackingPosition>0000</trackingPosition>
              <trackingStatus>editing</trackingStatus>
            </myData>
          </metadata>
        </ANY>
      </x:XData>
    </XmlDataProvider>
  </UserControl.Resources>
</p:EditorPage>
```

In this example, the custom metadata elements trackingPosition and trackingStatus are added to a custom myData section in the item’s metadata and the elements include default values. Custom metadata elements are allowed in ArcGIS metadata. They must be added within a separate section of the ArcGIS metadata XML document that is unique for your organization. The XSLT stylesheet used to display metadata must be updated later to show any information the custom elements contain. 

Learn how to [customize the metadata display](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Customize-the-metadata-display)

12. If any additional resources are required, add them to the page within the ResourceDictionary. Each resource must have a unique Key. This example provides another XmlDataProvider with a set of values that will appear in a custom drop-down list. The values are specified as XML data with the Key OrgStatusCodes. 

```xml
<pages:EditorPage … >
  <UserControl.Resources>
    <XmlDataProvider x:Key="CustomXmlRecord1" XPath="/"
                     IsAsynchronous= "False"
                     IsInitialLoadEnabled= "True">
      …
    </XmlDataProvider>
    <XmlDataProvider x:Key="OrgStatusCodes" XPath="/"
                     IsAsynchronous= "False"
                     IsInitialLoadEnabled= "True">
      <x:XData>
        <ANY xmlns="">
          <statuscodes>
            <status>editing</status>
            <status>complete</status>
            <status>reviewed</status>
            <status>published</status>
            <status>rejected</status>
          </statuscodes>
        </ANY>
      </x:XData>
    </XmlDataProvider>
  </UserControl.Resources>
</pages:EditorPage>
```

13. Controls on the page are positioned using a stack panel within a top-level grid. Place these on the page following its resources. A page that has an entry in the table of contents should use the style "EditorFrontPageStyle". 

```xml
<p:EditorPage>
  <UserControl.Resources>
    …
  </UserControl.Resources>
  <Grid Style="{DynamicResource EditorFrontPageStyle}">
    <StackPanel>
      …
    </StackPanel>
  </Grid>
</p:EditorPage>
```

24. The first control on the page is always the page title, which is the first child of the stack panel. The page title is displayed using a Label control that has the style EditorPageTitle. The Label control’s Content attribute specifies its text; identify the LABEL_TITLE string resource by typing r:Resources.LABEL_TITLE. When the namespaces were defined for this XAML page, xmlns:r was set appropriately to allow you to access the project’s properties.

```xml
<Grid Style="{DynamicResource EditorFrontPageStyle}">
  <StackPanel>
    <!-- page title -->
    <Label Style="{DynamicResource EditorPageTitle}"
            Content="{x:Static r:Resources.LABEL_TITLE}"/>
    …
  </StackPanel>
</Grid>
```

25. Add string resources for the two controls that will be added to the custom page to edit the trackingPosition and trackingStatus metadata elements. On the Resources tab in the project’s properties, provide strings to label these controls with resource identifiers such as LABEL_POSITION and LABEL_STATUS. ToolTip strings are also needed for these controls to describe the content that should be provided in each case. For example, add strings with the resource identifiers, LABEL_POSITION_TIP and LABEL_STATUS_TIP. Sample text for these strings is illustrated below.

_IMAGE_

26. On the XAML page, prepare to add controls that allow you to manipulate the metadata content. These will be added to the stack panel below the Label that provides the page title. 

Because more than one control will be used to edit a set of metadata elements that begin with the same XPath, these controls should be organized and positioned on the page within a list box. The ListBox control identifies the base XPath from which its controls will operate: /metadata/myData. Because there are multiple controls in the group, add a stack panel inside the ListBox as illustrated below. 

```xml
<StackPanel>
  <!-- page title -->
  <Label Style="{DynamicResource EditorPageTitle}"
         Content="{x:Static r:Resources.LABEL_TITLE}"/>

  <!-- custom metadata elements -->
  <ListBox Style="{DynamicResource EditorNoScrollListBoxStyle}"
            ItemsSource="{Binding XPath=/metadata/myData}">
    <ListBox.ItemTemplate>
      <DataTemplate>
        <StackPanel>
          
        </StackPanel>
      </DataTemplate>
    </ListBox.ItemTemplate >
  </ListBox>
</StackPanel>
```

27. Add a control that edits the trackingPosition element. A Label must be provided to identify the metadata element, along with a TextBox control that allows you to edit its content. These controls are grouped together using a dock panel, which is placed within the list box’s stack panel. 

Set the Label control’s Content attribute to use the LABEL_POSITION string resource. Set the TextBox control’s ToolTip attribute to use the LABEL_POSITION_TIP string resource. When using the ArcGIS metadata editor, if you hover over the text box, its ToolTip string will appear in the Help panel at the bottom of the editor. Set the controls to use the same style as other controls in the editor.

Complete the binding to the metadata XML document by specifying the remainder of the XPath for the metadata element associated with the TextBox control. Set the TextBox control’s XPath to trackingPosition. Any text provided with this control will be stored in the metadata XML document in the following location: /metadata/myData/trackingPosition. 

```xml
<StackPanel>
  <!-- page title -->
  <Label Style="{DynamicResource EditorPageTitle}"
         Content="{x:Static r:Resources.LABEL_TITLE}"/>

  <!-- custom metadata elements -->
  <ListBox Style="{DynamicResource EditorNoScrollListBoxStyle}"
            ItemsSource="{Binding XPath=/metadata/myData}">
    <ListBox.ItemTemplate>
      <DataTemplate>
        <StackPanel>
          
          <!-- tracking position -->
          <DockPanel LastChildFill="True"
                      HorizontalAlignment="Stretch">
            <Label DockPanel.Dock="Left"
                    Style="{DynamicResource EditorHLabelNoIdentStyle}"
                    Content="{x:Static r:Resources.LABEL_POSITION}"/>
            <TextBox ToolTip="{x:Static r:Resources.LABEL_POSITION_TIP}"
                    Style="{DynamicResource EditorTextBoxStyle}"
                    Text="{Binding XPath=trackingPosition, Mode=TwoWay}"/>
          </DockPanel>

        </StackPanel>
      </DataTemplate>
    </ListBox.ItemTemplate >
  </ListBox>
</StackPanel>
```

28. Add controls to the list box’s stack panel to edit the trackingStatus element. A Label must be provided to identify the metadata element, along with a ComboBox control to edit its content. These controls are grouped together using a second dock panel.

Set the Label control’s Content attribute to use the LABEL_STATUS string resource. Set the ComboBox control’s ToolTip attribute to use the LABEL_STATUS_TIP string resource. Set the controls to use the same style as other controls in the editor.

The values that will appear in the drop-down list were defined as a resource for this page in the XmlDataProvider with the Key OrgStatusCodes. To display these values in the list, set the ComboBox control’s ItemsSource property to use the resource with the OrgStatusCodes Key, and use its XPath property to select data from the status elements in that resource. The values that will appear in the list are the values stored in the status XML elements.

Meanwhile, the ComboBox.SelectedValue binding determines where the selected value will be stored in the item’s metadata. Its XPath property specifies the remainder of the XPath that was started by the ListBox; when set to trackingStatus, the value selected in the ComboBox will be stored in the metadata XML document in the following location: /metadata/myData/trackingStatus. 

```xml
<ListBox Style="{DynamicResource EditorNoScrollListBoxStyle}"
          ItemsSource="{Binding XPath=/metadata/myData}">
  <ListBox.ItemTemplate>
    <DataTemplate>
      <StackPanel>
          
        <!-- tracking position -->
        <DockPanel LastChildFill="True"
                    HorizontalAlignment="Stretch">
          …
        </DockPanel>

        <!-- tracking status -->
        <DockPanel LastChildFill="True"
                    HorizontalAlignment="Stretch">
          <Label DockPanel.Dock="Left"
                  Style="{DynamicResource EditorHLabelNoIdentStyle}"
                  	 Content="{x:Static r:Resources.LABEL_STATUS}"/>

          <ComboBox ToolTip="{x:Static r:Resources.LABEL_STATUS_TIP}"
                     Loaded="PostProcessComboBoxValues" 
                     SelectionChanged="ComboBoxSyncSelectionChanged" 
                     Style="{DynamicResource EditorHComboBoxStyle}" 
                     IsEditable="False" 
                     ItemsSource="{Binding Source={StaticResource 
                            OrgStatusCodes}, XPath=//status}" 
                     DisplayMemberPath="." 
                     SelectedValuePath=".">

            <ComboBox.SelectedValue>
              <Binding XPath="trackingStatus" Mode="TwoWay"/>
            </ComboBox.SelectedValue>

          </ComboBox>
        </DockPanel>

      </StackPanel>
    </DataTemplate>
  </ListBox.ItemTemplate >
</ListBox>
```

12. Open the Config.daml page. By default, as described in [Build your first ArcGIS Pro metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in), the custom metadata editor will include all pages required to create metadata that complies with the ISO 19115/19139 metadata standards. All pages in the custom editor will be derived from the custom metadata editor add-in. 

    An entry is already present in the custom metadata editor's configuration for the custom page. It is included at the bottom of the Overview section following the comment:

```xml
<!-- TODO add your custom pages for Overview here -->
<page class="CustomMetadataEditor1.Pages.CustomPage">
  <validation>
  </validation>
</page>
```

13. As described in [Build your first ArcGIS Pro metadata editor](https://github.com/ArcGIS/arcgis-pro-metadata-toolkit/wiki/Build-your-first-ArcGIS-Pro-metadata-editor-add-in), build the CustomMetadataEditor project. Make sure there are no errors that prevent the project from building successfully. An .esriAddinX file is created and automatically added to ArcGIS Pro.  

14. Start ArcGIS Pro, and click Settings on the Start Page.
15. Click Options, and click the Metadata tab in the Options dialog box. Click the custom metadata style in the drop-down list, for example, CustomMetadataEditor1 Metadata Toolkit, then click OK

16. Click New, and click Catalog in the Blank Templates list. 
17. Make sure the Details panel is open in the active Catalog view, then click Project in the Catalog view's Contents pane.
18. On the Catalog tab on the ribbon, in the Metadata group, click Edit. The Metadata view opens. All pages typically associated with the ISO 19139 metadata style are present in the editor.
19. In the Resource section, click the Content page. 


29. Close any XAML pages that are open in Visual Studio.
30. Build the Visual Studio project to create a Release DLL for Any CPU. This creates a .dll in the project’s bin folder. Make sure there are no errors that prevent the project from building successfully.
31. Copy the resulting .dll file, such as CustomPages.dll, to the <ArcGIS Installation Location>\bin folder.
32. Create a custom metadata style that will load the custom page into the ArcGIS metadata editor. In the <ArcGIS Installation Location>\Metadata\Config folder, make a copy of the configuration file for the metadata style you would normally use. For example, if you would normally use the FGDC CSDGM Metadata style, copy the FGDC CSDGM Metadata.cfg file. Give the copied file an appropriate name such as My FGDC CSDGM Metadata; this is how the metadata style will appear in the Metadata Style drop-down list in the Options dialog box. 
33. Open the new metadata style configuration file in an XML editor such as Visual Studio.
34. Edit the custom metadata style configuration file to include the custom page in the ArcGIS metadata editor for this metadata style. 

Add a new page element to the configuration file in the appropriate location. For example, if you add it after the closing tag for the ItemInfo page, the custom page will appear in the Overview section after the Item Description page.

Add a class attribute to the page element using the following format: 

```xml
<page class="[Namespace].[Page class name],[Assembly name]"></page>
```

For this example, the project’s namespace is CustomPageNS, the page’s class name is MyPage1, and the project’s assembly name is CustomPages. The assembly, namespace, and class names are all case-sensitive. This page’s entry in the metadata style configuration file would look like the example below.

```xml
<section class="ESRI.ArcGIS.Metadata.Editor.Sections.Overview">
  <page class="ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo">
    <validation>
      …
    </validation>
  </page>
  <page class="CustomPageNS.MyPage1,CustomPages"/>
  …
</section>
```

When this custom metadata style is used in ArcGIS, all pages in the metadata editor are derived from the ESRI.ArcGIS.MetadataEditor.dll that is provided with ArcGIS for Desktop, except the custom Tracking Info page. The MyPage1 page will be loaded into the ArcGIS metadata editor from the CustomPages.dll.

35. Save the changes that have been made to the My FGDC CSDGM Metadata.cfg file and close the file.
36. Start an ArcGIS for Desktop application such as ArcCatalog.
37. Open the application’s Options dialog box, for example, by clicking Customize > ArcCatalog Options.
38. Click the Metadata tab.
39. Choose the custom metadata style in the drop-down list, for example, My FGDC CSDGM Metadata.

_IMAGE_

40. Click OK.
41. View an item’s metadata in the Description Tab. 
If the ArcGIS for Desktop application was already running and the Description tab was active, click another tab and click the Description tab again to reload the ArcGIS metadata editor based on the new metadata style’s configuration.
42. Click Edit. 
43. The custom page appears in the appropriate place in the ArcGIS metadata editor’s table of contents alongside the standard metadata editor pages provided with ArcGIS. Click the Tracking Status drop-down list. Select a value in this list. 

_IMAGE_

44. Click Save. 
If you examine the XML structure of the item’s metadata, you can see that the following custom content is now included in the document alongside the rest of the ArcGIS metadata content.

```xml
<metadata>
  <myData>
    <trackingPosition>quality assurance</trackingPosition>
    <trackingStatus>reviewed</trackingStatus>
  </myData>
</metadata>
```

If you were to provide this custom page to someone else, it should be accompanied by a custom metadata stylesheet that is able to display the content that may be provided in the custom metadata elements. The custom metadata style that includes the custom page in the metadata editor must also reference the custom stylesheet that should be used for the metadata display.

## Including custom pages

If you create a custom page for the ArcGIS metadata editor, you must also create a custom metadata style that loads the custom page into the editor. Any libraries containing custom pages should be distributed along with a custom metadata style so a person can immediately use the custom pages. Copy the appropriate metadata style and add your custom page to it.

If your custom page does not have any validation rules, it can be added to the appropriate section using the following format. A metadata style may include pages from several different custom libraries.

```xml
<page class="[Namespace].[Page class name],[Assembly name]"></page>
```

The namespace, page class name, and assembly name are all case-sensitive. Examples of building custom pages and adding them to a custom metadata style are provided later in this document.

If you don’t want to build the samples from scratch, some example Visual Studio projects and custom metadata styles are provided. Open and build the Custom Pages project and copy the resulting CustomPages.dll to the <ArcGIS Installation Location>\bin folder. Copy the custom CustomPages.cfg metadata style to the <ArcGIS Installation Location>\Metadata\Config folder. Copy the custom XML.xsl stylesheet to the <ArcGIS Installation Location>\Metadata\Stylesheets folder. 

After adding a custom metadata style to the <ArcGIS Installation Location>\Metadata\Config folder, the next time the Options dialog box is opened for an ArcGIS for Desktop application, the new style will appear in the Metadata Style list. When you click Apply or OK, the Windows registry is updated to reference the appropriate metadata style configuration file at HKEY_CURRENT_USER\Software\ESRI\Desktop10.6\Metadata\Config. The CurrConfig value is set to the name of the configuration file without the .cfg file extension. The metadata style identified in the registry will be consulted when any ArcGIS for Desktop application accesses and manages an item’s metadata to determine which settings to use. 

If you select the Custom Pages metadata style, the metadata display shows the metadata’s XML structure. If you edit an item’s metadata, a custom Tracking Info page appears in the ArcGIS metadata editor’s table of contents following the Item Description page. After saving your changes, you can see the custom metadata elements added by the custom page in the item’s metadata content.
