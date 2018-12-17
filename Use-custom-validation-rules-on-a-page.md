With ArcGIS for Desktop 10.1 and later, validation within the ArcGIS metadata editor is accomplished outside the traditional WPF validation framework. This new framework was put in place to support the various and complex methods with which metadata content is evaluated for different metadata standards. 

When you start editing an item’s metadata, the validation rules for the pages in the ArcGIS metadata editor are tested. Every metadata style defines its own set of validation rules that are evaluated for each page included in the ArcGIS Metadata Toolkit. Each XAML page must know about any rules associated with the content it manages so the page can react appropriately when problems are found. When the XPath associated with a control on the XAML page matches an XPath calculated from the validation tests in a metadata style, the ArcGIS metadata editor’s framework reacts accordingly. If the validation rule fails, the editor can:

- Locate the appropriate controls on the page.
- Provide an appropriate red background for the controls to indicate a problem. 
- Display the correct error message at the top of the page.
- Show a red X on the page’s icon in the metadata editor’s table of contents. 

If all of a page’s validation rules pass, the metadata editor will show a green check mark on the page’s icon in the editor’s table of contents.

## Modify validation rules for FGDC CSDGM metadata content

The FGDC CSDGM Metadata style that is installed with ArcGIS Pro has the following overall format. 

```xml
<categories>
  <insertCategory id="esri_metadata_metadataEditors">
    <insertComponent id="esri_metadata_metadataEditor_fgdc" className="FGDCMetadataEditor">
      <content type="FGDC" id="FGDC CSDGM Metadata" displayName="FGDC CSDGM Metadata">
        <metadataConfig ArcGISProfile="FGDC" ValidatePages="True">
          <validationNamespaceURI>metadata</validationNamespaceURI>
          <validationSchemaURL>http://www.fgdc.gov/schemas/metadata/fgdc-std-001-1998.dtd</validationSchemaURL>
          <tranformStyle>FGDC</tranformStyle>
          <viewerXslt>Metadata\Stylesheets\ArcGISProFull.xsl</viewerXslt>
          <editor>
            <forms>
              <section class="CustomMetadataEditor1.Sections.Overview">
                <page class="CustomMetadataEditor1.Pages.MTK_ItemInfo"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_Keywords"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_DatasetCitation"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ResourceCitationContacts"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ContactManager"></page>
              </section>
              <section class="CustomMetadataEditor1.Sections.Metadata">
                <page class="CustomMetadataEditor1.Pages.MTK_MetadataDetails"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_MetadataContacts"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_MetadataMaintenance"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_MetadataConstraints"></page>
              </section>
              <section class="CustomMetadataEditor1.Sections.Resource">
                <page class="CustomMetadataEditor1.Pages.MTK_ResourceDetails"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ResourceExtent"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ResourcePoc"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ResourceMaintenance"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ResourceConstraints"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_SpatialRepresentation"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_ContentInformation"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_DataQuality"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_LI_Lineage"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_DistributionInfo"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_EntityAttributeInfo"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_References"></page>
                <page class="CustomMetadataEditor1.Pages.MTK_GeoprocessingHistory"></page>
              </section>
            </forms>
          </editor>
        </metadataConfig>
      </content>
    </insertComponent>
  </insertCategory>
</categories>
```

This metadata style is intended to author complete ArcGIS metadata content that conforms to the FGDC CSDGM metadata standard. When that content is shared outside of the ArcGIS platform in the FGDC CSGDM XML format, or when metadata is imported from the FGDC CSDGM XML format to an ArcGIS item, the installed translators for this style are referenced using the transformStyle keyword “FGDC”. Complete ArcGIS metadata content is displayed using the full metadata stylesheet, ArcGISProFull.xsl.

The pages used to author ArcGIS metadata content are divided into three sections: a general overview of the item, details about the metadata itself, and detailed information about the item's data. 

The FGDC CSDGM standard requires many metadata elements to be provided. The validation rules used by ArcGIS Pro are intentionally left out of the example above because they are extensive. However, because the Validate Pages property has the value “True”, the FGDC CSDGM Metadata style used in ArcGIS Pro uses those validation rules to guide you through the process of creating CSDGM-compliant metadata content. As you type, validation error messages will appear at the top of a page to indicate if additional content must be provided. 

Suppose you generally want to follow the FGDC CSDGM guidelines, but you prefer to record a smaller amount of information than the standard requires, there are a couple different options.
- You can leave the pages in the metadata editor as they are, but change the rules that appear in the metadata editor to require less information.
- If you want to keep a page in the metadata editor, but no information on that page should be considered required, remove the entire validation group of elements.
- You can also delete individual rules from a page as appropriate. 

In this example, the Overview > Citation page validation rules have been modified to eliminate all rules pertaining to optional metadata content that may be provided; the change was made to a copy of the FGDC CSDGM Metadata.cfg file. 

```xml
<page class="ESRI.ArcGIS.Metadata.Editor.Pages.DatasetCitation">
  <validation>
    <for xpath="//dataIdInfo/idCitation[resTitle | date]">

      <!-- title is required -->
      <exists xpath="resTitle[. != '']" ref="resTitle"/>

      <!-- publication date is required -->
      <exists xpath="date/pubDate[. != '']" ref="pubDate"/>

    </for>            
  </validation>
</page>
```

Adding custom validation rules is discussed in Customizing the validation rules for a page. 


## Overview of the validation framework

Take a look at any metadata style in an XML editor such as Visual Studio. The validation rules for the Overview > Item Description page always begin as illustrated below. All of the rules for a page are defined in a validation element within the page element.

```xml
<page class="ESRI.ArcGIS.Metadata.Editor.Pages.ItemInfo">
  <validation>
        
    <!-- title -->
    <exists xpath="/metadata/dataIdInfo/idCitation/resTitle[. != '']" ref="resTitle"/>
    …

  </validation>
</page>
```

Each validation rule defined targets a specific XPath or set of XPaths that may exist in an ArcGIS metadata format XML document. There are different types of validation rules.

The basic validation rule is one that tests if a mandatory element has content. In the example shown below, this type of validation rule is defined using an exists element. The test itself is defined in the xpath attribute, highlighted in blue below; it provides a query that is performed against the item’s ArcGIS metadata XML document and returns True or False. This example checks if a descriptive title has been provided for the item. A validation rule also has a label defined in the ref attribute, highlighted in yellow below.

```xml
<exists xpath="/metadata/dataIdInfo/idCitation/resTitle[. != '']" ref="resTitle"/>
```

An item’s descriptive title is stored at the XPath: /metadata/dataIdInfo/idCitation/resTitle. The test at the end of the XPath, [. != ''], checks if the resTitle element has content. If the resTitle element has content, it is not empty, and the test returns True—the validation rule passes. If the element identified by the test’s XPath doesn’t exist, or if it exists but is empty, the test returns False; the validation rule fails and the XPath and its label are passed through the ArcGIS metadata editor’s validation framework. 

Validation rules are always defined in the top-level XAML pages referenced by the metadata style configuration file, not in subpages that define controls referenced by the top-level XAML page. The Item Description page in the ArcGIS metadata editor is defined by the ItemInfo.xaml page; you can find it in the CustomMetadataEditor project’s Pages folder when you open the project in Visual studio. The XAML page determines which controls appear on the page and defines which error messages may appear at the top if any validation rules fail. A portion of the ItemInfo.xaml page is illustrated below. 

```xml
<UserControl.Resources>
  … 
  <!-- validation issues -->
  <v:MetadataIssueInfo x:Key="resTitle" Message="{x:Static r:Issues.resTitle_REQ}" />
  … 
</UserControl.Resources>

<Grid Style="{DynamicResource EditorFrontPageStyle}">
  <StackPanel>
    <Label … Content="{x:Static r:Resources.SEC_ITEMINFO}"/>      
    <ListBox … ItemsSource="{Binding XPath=/metadata/dataIdInfo/idCitation}">
      <ListBox.ItemTemplate>
        <DataTemplate>
          <DockPanel …>
            <Label … Content="{x:Static r:Resources.LBL_ITEMINFO_TITLE}"/>
            <TextBox … ToolTip="{x:Static r:Definitions.CI_Citation_title}"
                v:Nav.AnchorName="resTitle,resTitle"
                Text="{e:MetadataElementSync XPath=resTitle}"/>
          </DockPanel>
        </DataTemplate>
      </ListBox.ItemTemplate>
    </ListBox>
    … 
    <!-- validate after all anchors are loaded -->
    <v:PageValidateControl/>
  </StackPanel>
</Grid>
```

At the top of the XAML page in its Resources section, several v.MetadataIssueInfo resources are defined. The first one for the ItemInfo.xaml page is associated with the resTitle validation rule and is illustrated above. The v.MetadataIssueInfo resource’s Key value must match the label provided in the metadata style configuration file for its associated validation rule; it is highlighted in yellow in the above example. The v.MetadataIssueInfo resource’s Message attribute specifies the text that will appear at the top of the page as the error message if the validation rule fails. For pages provided with ArcGIS for Desktop, the error messages are derived from the ArcGIS metadata editor’s internal string resources, which are translated into many different languages. 

The item’s descriptive title is associated with a TextBox control defined in the ItemInfo.xaml page. As discussed in the previous sample that customized a codelist for a page provided with ArcGIS for Desktop, the XPath associated with the TextBox control is partly determined by the XPath to which its parent ListBox is bound: /metadata/dataIdInfo/idCitation; this XPath sets the current XML context for the controls within the ListBox. The TextBox control’s Text attribute appends resTitle to the current XML context, as specified by the ListBox. Any text provided with this control is stored in the /metadata/dataidInfo/idCitation/resTitle XPath in the item’s metadata XML document. The XPath bindings for the ListBox and TextBox controls are highlighted in blue in the above example. 

The XAML page also has an anchor on the page associated with the validation rule, defined by the TextBox control’s v:Nav.AnchorName attribute. In this example, the title’s TextBox control’s v:Nav.AnchorName attribute has the value “resTitle,resTitle”; this is a <label,XPath> pair. Below, the label portion of the value is highlighted in yellow, and the XPath portion of the pair is highlighted in blue. 

```xml
<TextBox … ToolTip="{x:Static r:Definitions.CI_Citation_title}"
    v:Nav.AnchorName="resTitle,resTitle"
    Text="{e:MetadataElementSync XPath=resTitle}"/>
```

The label portion of the anchor’s <label,XPath> pair matches the value of the ref attribute in the metadata style configuration file and also the Key for the v.MetadataIssueInfo resource in the XAML page. The anchor ties the error message at the top of the page with this specific control.

The XPath portion of the anchor’s <label,XPath> pair matches the portion of the XPath specified in the TextBox control’s binding. This XPath is also appended to the current XML context, as specified by the ListBox. The anchor’s XPath matches the XPath to which the TextBox control is bound and the validation rule’s XPath: /metadata/dataidInfo/idCitation/resTitle. The anchor’s presence on the TextBox control ensures the control’s background will turn red when the associated validation rule fails. The control’s display style is aware of the validation framework and will change the appearance of the control appropriately when a validation rule fails. 

When the Overview > Item Description page is loaded, the metadata editor evaluates the validation rule tests defined in the metadata style. If a title is stored in the item’s metadata, a validation rule that checks if a title exists will pass and no further action is taken. If all validation rules pass for this page, it will have a green check mark on its icon in the editor’s table of contents. 

However, if a title isn’t stored in the item’s metadata, the title validation rule’s XPath and reference label are passed to the XAML page. An error message is found on the XAML page with a Key that matches the validation rule’s label; the text associated with the error message is displayed at the top of the page. The XAML page takes the XPath associated with the rule and compares it to the XPaths of the anchors on the page. When an appropriate anchor is found, the control on which the anchor is located will change its display appropriately—for a TextBox, its background will turn red to indicate content must be provided in that control.

When you type a descriptive title into a red, empty title TextBox control, that content is stored in the /metadata/dataIdInfo/idCitation/resTitle XPath in the metadata XML document. When the TextBox control loses focus, validation occurs on the page. The title validation rule is evaluated again and the test passes because the appropriate element in the item’s metadata exists and has content. The error message is removed from the list at the top of the page, and the TextBox’s background is no longer red. If there are no other validation errors on the page, its icon will have a green check mark in the table of contents.

It is important that the XPaths specified for the validation rule, the input control’s content, and the anchor all match. If the control’s XPath doesn’t match, when content is provided, the error message won’t be cleared. If the validation rule’s XPath doesn’t match the control, the validation rule could fail, but the page won’t indicate that a problem has occurred or it may not detect the content that already exists. 

The error list at the top of the page is designed to support browsing. That is, if you click an error in the list at the top, the page should scroll down to the position where the anchor associated with that error message occurs on the page and the control where you can correct that error. This can be accomplished because the anchor’s label matches the validation rule’s label and the error message’s Key.

Note: Browsing from the error message to the appropriate control on the page works in many cases, but, unfortunately, it is not always successful in the current version of ArcGIS for Desktop. The control that allows you to provide the required but missing content may occur within a group of elements that haven’t yet been added to the page. Or, the controls may occur within an expander that is closed and will not automatically open. Also, for some controls that appear in the metadata editor, the display styles are unaware of the validation framework and will not change their state to indicate a problem. Future releases of ArcGIS should resolve these problems.

## Setting conditions for validation rules

Conditions can be added that determine if a validation rule will be evaluated. A condition is defined by providing a for element and providing a test in its xpath attribute. The query in the xpath attribute is performed against the item’s ArcGIS metadata XML document. This query should return a set of XML nodes instead of a True or False result. If nodes are returned by the condition, any validation rules defined within the for element will be evaluated. For example, two additional rules on the Item Description page are illustrated below. 

```xml
<!-- abstract -->
<for xpath="/metadata[not(tool)]">
  <exists xpath="dataIdInfo/idAbs[. != '']" ref="idAbs"/>
</for>

<!-- tool summary -->
<for xpath="/metadata[tool]">
  <exists xpath="tool/summary[. != '']" ref="toolSummary"/>
</for>
```
            
A geoprocessing tool’s metadata will always include a tool element that contains information specific to tools such as their parameters. The first validation rule’s condition only returns True when the item is not a tool; that is, the item’s metadata does not contain the tool element. The second validation rule only returns True when the item is not a tool. These xpath queries return all the descendants of the root node and check if one of those elements is or none of them are the tool element. 

If the first condition is successful, its validation rule is evaluated to check if an abstract has been provided. If the second condition is successful, its validation rule is evaluated to check if a tool summary has been provided. In both cases, the exists element’s xpath attribute provides a relative XPath to test. The validation rules are evaluated by querying the XML nodes returned by the condition test. The first validation rule succeeds only if content is saved in the /metadata/dataIdInfo/idAbs element. The second validation rule succeeds only if content is saved in the /metadata/tool/summary element.

Many validation rules can be associated with the same condition by providing many exists elements within the appropriate for element. The example below is from the Resource > Extents page. This rule is designed to ensure that both a minimum and a maximum value are provided.

```xml
<!-- vertical max and min -->
<for xpath="//dataExt//vertEle[*]">
  <exists xpath="vertMinVal[. != '']" ref="vertMinVal"/>
  <exists xpath="vertMaxVal[. != '']" ref="vertMaxVal"/>
</for>
```

The condition specified by the for element ensures the validation rules will only be evaluated if the vertical extent element has a child element; that is, if either a maximum or minimum value has already been provided. If the condition has been satisfied, the validation rules are evaluated. The first rule checks if a minimum value has been provided, and the second rule checks if a maximum value has been provided. If one of these values is missing, the appropriate error message will appear indicating that the missing value must be provided, and the appropriate control will turn red.


## Adjusting the XPath to which a validation rule applies

In some cases, a value in one element is only required depending on the existence of or the content in another element. The validation rule below is defined for the Resource > Details page. In this example, if the scale of an item is described by providing a distance, then a unit of measurement is required.

```xml
<!-- scale -->
<for xpath="//dataIdInfo//scaleDist[value != '']">
  <exists xpath="value[@uom != '']" ref="uom,@uom"/>
</for>
```

The condition selects any scale distance elements describing the item if content is stored in its value element. For the selected scale distance, the validation rule is evaluated to see if the value element has content in a uom attribute. If the /metadata/dataIdInfo/dataScale/scaleDist/value element has content, but it doesn’t have a uom attribute, or a uom attribute is present but empty, the validation rule fails. 

Because of the manner in which the validation rule is defined, the XML context of this test is the value element. However, it is the uom attribute whose content must be fixed. To resolve this, the existing element’s ref attribute defines a <label,XPath> pair. The label portion of the pair is passed to the XAML page as-is. The XPath portion of the pair is used to modify the XPath associated with this test, and the correct XPath is passed to the XAML page. In this example, @uom is added to the current XML context, and the /metadata/dataIdInfo/dataScale/scaleDist/value/@uom XPath is passed to the XAML page.

In the ResourceDetails.xaml page, the metadata validation rule’s error message is defined because this is the top-level XAML page referenced by the metadata style. The error message is displayed on the page because its Key matches the validation rule’s label. There are also several containers and various controls that provide access to many metadata elements. 

```xml
<UserControl.Resources>
  <v:MetadataIssueInfo x:Key="uom" Message="{x:Static r:Issues.UOM_REQ}" />
</UserControl.Resources>

<Grid … >
  <StackPanel>
    <ListBox … ItemsSource="{Binding XPath=/metadata/dataIdInfo[1]}">
        … 
        <!-- resolution -->
        <ListBox … ItemsSource="{Binding XPath=dataScale}">
                … 
                <!-- resolution -->
                <pages:MD_Resolution/>
```

For the portion of the page where the item’s resolution is specified, the current XML context is set to /metadata/dataIdInfo[1]/dataScale. This is determined by the manner in which the controls are bound to the XML document, as highlighted in yellow above. The [1] in the XPath indicates that only the first dataIdInfo element will be edited by controls on the page; the ArcGIS metadata editor is designed to only describe one item at a time—the current ArcGIS item. The input controls that allow you to provide resolution information are defined in the MD_Resolution XAML page; this reference is highlighted in yellow above.

A portion of the MD_Resolution.xaml page is illustrated below. It provides a ListBox control that further sets the XML context. That ListBox contains the TextBox control for providing a distance in the value element, and also another ListBox control that sets the XML context to the value element. Then the XAML page references the UCUM_Length.xaml page, which provides the actual drop-down list. These points are highlighted in yellow below.

```xml
<!-- distance resolution -->
<ListBox … ItemsSource="{Binding XPath=scaleDist}">
    … 
    <!-- distance resolutinon -->              
    <TextBox … Text="{e:MetadataBinding XPath=value}" />

    <!-- units -->
    <ListBox … ItemsSource="{Binding XPath=value}">
        … 
        <!-- uom chooser -->
        <p:UCUM_Length … />
```

The units of measure drop-down list is defined on the UCUM_Length.xaml page, a portion of which is illustrated below. It provides a ComboBox control that allows people to select a value from a list. This control is bound to the /metadata/dataIdInfo[1]/dataScale/scaleDist/value/@uom attribute. The anchor for the validation rule’s error message is also defined in this XAML page on the ComboBox. The anchor must provide the same @uom XPath in its <label,XPath> pair as the ComboBox uses in its SelectedValue property to set the XPath correctly. 

```xml
<!-- uom chooser -->
<ComboBox … v:Nav.AnchorName="uom,@uom" … >
  <ComboBox.SelectedValue>
    <e:MetadataBinding XPath="@uom"/>
  </ComboBox.SelectedValue>
</ComboBox>   
```

When a unit of measure is missing, the error message “value units is required” appears at the top of the Resource > Details page. The unit of measure drop-down list has a red background because a value hasn’t been selected. If you click the error message, the page scrolls down until the units of measure drop-down list is visible at the bottom of the page. The page has a red X on its icon in the table of contents. Because the validation components are coordinated with the input control, when a value is selected from the drop-down list, the validation rule passes, the error message disappears, and the control’s display style returns to normal. 

## Rules that depend on other elements, and showing messages without turning a control red

Metadata standards include rules where there is a set of metadata elements and a value must be provided in one of them. One example from the ISO 19115 metadata standard concerns the geographic location of a dataset. If a metadata document’s hierarchy level indicates the metadata describes a dataset, content must be provided describing the dataset’s extent, either as a bounding box or as a well-known place identifier. In the ArcGIS metadata editor, this rule is defined for the Resource > Extents page in the ISO 19139 metadata style, and is illustrated below. 

```xml
<!-- either a bounding box or a geographic description (identifier) must be provided if the item's hierarchy level is "dataset" -->
<for xpath="/metadata[mdHrLv/ScopeCd/@value = '005']">
  <or ref="dataExtReq">
    <exists xpath="//dataExt//GeoBndBox[*]"/>
    <exists xpath="//dataExt//GeoDesc/geoId/identCode[. != '']"/>
  </or>
</for>
```

This condition tests if the metadata describes a dataset by checking if the scope code stored in the metadata hierarchy level element is the dataset code. The overall validation rule is defined by an or element, which in turn contains many individual validation rules. The or element indicates that if any of the enclosed validation rules succeed, the overall validation rule passes. If all the enclosed validation rules fail, the overall validation rule fails. The label for the overall validation rule is provided on the or element.

The error message associated with this validation rule is defined on the ResourceExtent.xaml page where its Key matches the validation rule’s label, as illustrated below. If the overall validation rule fails, an error message appears at the top of the Resource > Extents page: either a bounding box or a geographic description (identifier) must be provided if the item’s hierarchy level is dataset.

```xml
<v:MetadataIssueInfo x:Key="dataExtReq" Message="{x:Static r:Issues.extent_dataExt_REQ}" />
```

However, an anchor matching the rule’s XPath has not been provided anywhere on the XAML page or its subpages. This is because there are no controls on the page at the time that would allow you to provide the required content. The green plus buttons are not tied into the validation framework at this time such that they would turn red to indicate you must click one of them to add the required information. 

When you click either the Add Bounding Box or the Add Geographic Description buttons, the XML fragments associated with those controls are added to the XML document, and the validation rules are evaluated again. The XPaths provided for the individual validation rules are constructed carefully to ensure that clicking Add Bounding Box or Add Geographic Description alone will cause the validation rule to pass. At that point, other conditions will succeed and cause their validation rules to fail; those messages will take over and ensure the content required for either a bounding box or a geographic description will be provided. If all bounding box or geographic description content is later deleted, the overall validation rule illustrated above will appear again.

The other aspect of this example is what happens if the value in the metadata hierarchy level element changes. The metadata hierarchy level’s content is managed by the Metadata > Details page.  If you choose a different value in the metadata hierarchy level drop-down list, the metadata style’s validation rules are reevaluated when the drop-down list loses focus. If the Resource > Extents page has a red X on its icon because neither a bounding box nor a geographic description has been provided, and you change the metadata hierarchy level element’s value on the Metadata > Details page to any value other than dataset, the Resource > Extents page icon will change to a green check mark. If the metadata hierarchy level element’s value is not “005”, the condition fails, and the overall validation rule is not evaluated.

Sometimes, a validation rule is dependent upon another metadata element’s value, and when you change the related element’s value, the metadata editor does not automatically evaluate the metadata style’s validation rules. If this occurs, you can force the editor to reevaluate the validation rules when its content changes by providing the v.Nav.Check attribute, which is highlighted in yellow in the example below. 

```xml
<TextBox … 
    Text="{e:MetadataBinding XPath=exDesc}"
    ToolTip="{x:Static r:Definitions.EX_Extent_description}"
    v:Nav.Check="True"/>
```

This example illustrates a case where the v.Nav.Check attribute was needed on the Resource > Extents page for the FGDC CSDGM Metadata style. A validation rule requires a description to be provided along with a temporal extent to identify the specific property of the item associated with the time, such as when the data was captured or when the item was published. Validation rules were not being evaluated automatically after content was provided in the Description text box. With the v:Nav.Check attribute set to True on that control, it forces the validation rules to be evaluated when the content in that control changes.

## Validation rules that cause many controls to turn red

When an item’s metadata includes contact information, metadata standards require you to provide some information identifying the contact. ISO 19115 requires you to provide the name of the individual, organization, or position associated with the contact information. The example below comes from the ISO 19139 metadata style’s rules for the Metadata > Contacts page; the first validation rule in the condition evaluates this requirement for the contact associated with the item’s metadata. 

```xml
<!-- contact name, org or role -->
<for xpath="//mdContact">
  <exists xpath="(rpIndName | rpOrgName | rpPosName)[. != '']/.." ref="party IndName,rpIndName OrgName,rpOrgName PosName,rpPosName"/>
  <exists xpath="role[RoleCd/@value != '']" ref="role"/>
</for>
```

This condition selects the /metadata/mdContact element; it will only exist in an item’s metadata if the New Contact button on the Metadata > Contacts page has been clicked or if a saved contact has been loaded onto the page. Once the mdContact element exists, the condition succeeds and the validation rules inside the element are evaluated. The first validation rule’s xpath checks to see if the name of the individual, organization, or position of the contact has been stored.

The desired effect is for one error message to display at the top of the page indicating that one of the three pieces of information must be provided. However, all three controls that allow you to enter an individual, organization or position name should turn red. This is accomplished by providing additional information in the validation rule’s ref attribute. The ref attribute’s value has four parts.

- Because of the manner in which the validation rule’s xpath is written, the XML context of the validation rule remains at /metadata/mdContact when the validation rule fails. The label “party” is associated with this XPath and sent to the XAML page as a <label,XPath> pair. 
- “IndName,rpIndName” is sent to the XAML page as a <label,XPath> pair; the associated XPath is /metadata/mdContact/rpIndName.
- “OrgName,rpOrgName” is sent to the XAML page as a <label,XPath> pair; the associated XPath is /metadata/mdContact/rpOrgName.
- “PosName,rpPosName” is sent to the XAML page as a <label,XPath> pair; the associated XPath is /metadata/mdContact/rpPosName.

The MetadataContacts.xaml page defines an error message that is associated with the first <label,XPath> pair. It displays the error message “name, organization, or position is required for the responsible party” on the page.

```xml
<v:MetadataIssueInfo x:Key="party" Message="{x:Static r:Issues.party_REQ}" />
```

The MetadataContacts.xaml page also references the controls defined in the CI_ResponsibleParty.xaml page, a portion of which is illustrated below. 

```xml
<!-- individual name -->
…
<TextBox … ToolTip="{x:Static r:Definitions.CI_ResponsibleParty_individualName}"
    v:Nav.AnchorName="IndName,rpIndName"
    Text="{e:MetadataBinding XPath=rpIndName}" />

<!-- organization -->
…
<TextBox … ToolTip="{x:Static r:Definitions.CI_ResponsibleParty_organisationName}"
    v:Nav.AnchorName="OrgName,rpOrgName"
    Text="{e:MetadataBinding XPath=rpOrgName}" />

<!-- position -->
…
<TextBox … ToolTip="{x:Static r:Definitions.CI_ResponsibleParty_positionName}"
    v:Nav.AnchorName="PosName,rpPosName"
    Text="{e:MetadataBinding XPath=rpPosName}" />
```

The three remaining <label,XPath> pairs are used to associate the validation rule with these three TextBox controls that allow you to provide an individual, organization, or position name for the contact. The validation rule is associated with the anchor on each of the three controls; they display with a red background when the validation rule fails. No error messages are defined on the Metadatacontacts.xaml page in association with the anchors on the individual TextBox controls.

When content is provided in any one of these three controls, the validation rules are evaluated again and this time both the condition and the validation rule will succeed. The error message is removed from the top of the page, and all three controls return to their normal display.

## Checking the data type of an element’s content

Validation rules up to this point have been concerned with the existence of an element and its content; they have not been concerned with the manner of content stored in an element. However, some metadata elements are expected to have content that conforms to a specific data type. 

Validation rules that address an element’s data type are specified directly on the controls in an XAML page, not in a metadata style’s configuration file. They are handled differently because they affect the ArcGIS metadata format as a whole instead of a specific metadata style. All metadata styles share the same underlying XML document. The same metadata element can’t store an Integer for one metadata style and a Real number for another metadata style. 

Do not change the data type of metadata elements that are accessed by ArcGIS software beyond the ArcGIS metadata editor. For example, if you changed the validation rules to allow text in the metadata element that is expected to store a number representing the scale denominator, ArcGIS for Desktop Search would be unable to use the information in that element to perform a spatial search appropriate for the map’s current scale.

A good example of a rule that influence’s an element’s data type can be found on the Resource > Extents page. Real numbers are required to be provided when describing an item’s vertical extent. The validation rules defined on the Resource Extent.xaml page are concerned with the existence of the vertical extent’s minimum and maximum values and are associated with the validation rules defined in the metadata style configuration files. 

The Resources section of the EX_VerticalExtent.xaml page defines two validation rules associated with the data type of an element’s content. MetadataRealRules is a class that can be used to check if the value stored at a specific XPath is a real number. 

```xml
<v:MetadataRealRules x:Key="vertMinVal" Msg="{x:Static r:Issues.vertMinVal_REAL}" />
<v:MetadataRealRules x:Key="vertMaxVal" Msg="{x:Static r:Issues.vertMaxVal_REAL}" />
```

Like the error messages defined on the top-level XAML pages, the Key attribute provided must be unique, and its value also serves as the validation rule’s label. Similarly, the Msg attribute specifies the text that will be displayed at the top of the page as an error message. Unlike the validation rules specified in a metadata style, these validation rules are only available to the controls defined on the same XAML page.

The TextBox controls defined on the EX_VerticalExtent.xaml page are used to provide the vertical extent’s minimum and maximum values, as illustrated below. 

```xml
<!-- minimum value -->
…
<TextBox … v:Nav.AnchorName="vertMinVal,vertMinVal" 
    v:MetadataRules.Rules="{StaticResource vertMinVal}"
    Text="{editor:MetadataBinding XPath=vertMinVal}" />

<!-- maximum value -->
…
<TextBox … v:Nav.AnchorName="vertMaxVal,vertMaxVal"
    v:MetadataRules.Rules="{StaticResource vertMaxVal}"
    Text="{editor:MetadataBinding XPath=vertMaxVal}" />
```

These controls have a v:MetadataRules.Rules attribute used to associate the control with the data type validation rule resource defined at the top of the XAML page. The validation rule whose Key value matches the value of the MetadataRules.Rules attribute will be used to test the control’s content and display the appropriate message if the content has the wrong data type. The labels associated with the data type validation rules are highlighted in gray in the example above. 

These controls are also associated with existence validation rules that are defined in the metadata style. They have a v:Nav.AnchorName attribute whose <label,XPath> pair associates the control with those rules and their error messages. The XPath of the anchor must match the XPath of the control’s content in the same manner as for other anchors. The labels are highlighted in yellow and the XPaths are highlighted in blue in the example above. Because the data type validation rules and existence validation rules use the same label, both sets of rules will use the same anchor on the input control. 

Sometimes you need to set upper and lower bounds on the numeric value that can be stored in an element. An example of this can be found on the MD_ImageDescription.xaml page, where controls for providing content describing the percentage cloud cover obscuring an image is defined as illustrated below. 

```xml
<v:MetadataRealRules x:Key="cloudCovPer" Msg="{x:Static r:Issues.CLOUDCOVER_PER}" Min="0" Max="100"/>
```

When the validation rule for real numbers is defined in the page resources, a minimum and maximum value for the control’s content is also specified. You can provide only a minimum or only a maximum value if it is appropriate to do so.

In other cases, a metadata element’s value must be an integer rather than a real number. An example of this can be found on the MD_VectorSpatialRepresentation.xaml page, where a count of the number of features in a dataset can be provided. Minimum and maximum values can also be provided for integer elements in the same manner, if it is appropriate to do so.

```xml
<v:MetadataIntegerRules x:Key="GeoObjCntRule" Msg="{x:Static r:Issues.geoObjCnt_INTEGER}"/>
```

For many metadata elements, data type validation rules aren’t required because compliance is enforced by the control itself. This is true for metadata elements that store Boolean, Date, and DateTime values, as well as elements that are expected to contain codelist values. 
