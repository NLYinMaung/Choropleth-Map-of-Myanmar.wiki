# 1. Townships List
This window is designated to be the Main window in using this map tool.\
The sequence of user actions is imagined to follow each window which can be opened from this main window.\
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/action_flow.png" width="90%" height="90%"/><br>
First, user opens the _Townships List_ window. Then select the township(s) that they want to work with.\
Then they commit these selected townships into _Committed Selections_ window, in which they can modify the list further.\
<br>
After these selected townships were committed to a list, they can be exported onto the WorkSheet as a table, with or without saving to a list under a user-defined name. This _Save_ selection as a list may be implemented in the release version.\
<br>
Then the user can fill up each township's data beside a corresponding township cell/range in the table on the WorkSheet.\
After that, this filled-up table can be imported back using the _Import_ button on _Exported Tables_ window.\
<br>
Once, _Import_ is successful, the selected township shapes will be colored based on the data entered into WorkSheet table.\
In the relase version, the user might be allowed to change the assigned colors like hue, saturation & lightness, though this feature is not guaranteed.

## 1.1. Basic Information
Currently, this window can be called up using the shortcut key _<b>F12</b>_.\
Main function: is to list all 330 townships under their own respective Districts under each corresponding State/Division in Myanmar.\
The function of each control on this window will be explained under the explanation for each one.
<!-- ![SRDTTS](images/SRDTTS.png)</br> -->
<!-- <img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/SRDTTS.png" width="493" height="477"/> -->
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/SRDTTS.png" width="40%" height="40%"/>

## 1.2. List of Controls:
### 1.2.1. ListView
<!-- ![ListView](images/LV_SRDTTS.png)\ -->
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS.png" width="40%" height="40%"/>

<!-- <img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS.png" width="439" height="285"/> -->

This Listview shows all 330 townships under each district to which those townships belong and also to each state/division to which each district in turn belongs, respectively.

The number of townships is only correct as far as available on Myanmar Information Management Unit <a href="http://themimu.info/" target="_blank" rel="noopener noreferrer">(MIMU)</a><i aria-hidden="true" class="fa fa-external-link-square"></i> as of 2020.
Future increase or decrease in numbers or inclusion of sub-townships/towns may or may not reflect current updates.

***

Selecting a listitem triggers automatic opening of 2 windows:
  - 1 showing a listview of currently selected listitem(s) and 
  - 1 showing a treeview emphasizing the hierarchy of currently selected listitem(s).

Both these windows are sticky to the _Townships List_ window and will go with it to any location and can switch each other's place at the right or at the bottom of the Main window.\
The option to turn on/off this auto-opening windows and/or selecting which window to open may be included in the Release version.

Once the 2 _Selected Items_ windows are visible, _*a*_ special clickable label will appear between _Opacity_ label and _SR_ label and _*another 2*_ between _Opacity%_ and _DT_ labels, on the Main/_Townships List_/<b>SRDTTS</b> window.\
Counting from top,
<ul>
  <li>the first one allows transfer of <i>Opacity</i> settings to <i>Selected Items</i> window on the right.</li>
  <li>the middle one allows transfer of <i>Opacity</i> settings to <i>Selected Items</i> window at the bottom.</li>
  <li>the last one changes color like a toggle and will transfer <i>Opacity</i> settings to both the other 2 windows at the same time and in real time.</li>
</ul>
<!-- ![ListView with selecteditem](images/LV_SRDTTS_selectedlistitems_lvandtv.png) -->
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_selectedlistitems_lvandtv.png" width="974" height="910"/>-->
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_selectedlistitems_lvandtv.png" width="80%" height="80%"/>

Information on these windows shall be explained further under their own sections.

### 1.2.2. ToggleButton - Find
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_tglbtn_find.png" width="80%" height="80%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_tglbtn_find.png" width="1024" height="468"/>-->
<!--![ListView Find button](images/LV_SRDTTS_tglbtn_find.png)-->

Find button is meant to be used for finding the name of a township/distrcit/state/region.\
But it will also show PCode values if PCode is set to visible and if matched with find keyword.

Initially and if there is no keyword in the _Find_ textbox and if the _AutoSize_ togglebutton is set to True, the _Find_ window will be smallest.\
But it will grow to a certain set size with each increase in keyword length as it was typed and matched. Apparently that behaviour can be suppressed.\
Further information shall be explained in more detail in their own respective section.

### 1.2.3 ToggleButton - 1->2,3
I know that this button's caption is cryptic at its best. But bear with me as choosing names is harder for me than writing code.\
What this button does,
<ul><li> visually, when turned ON, is, it causes the <i>MultiSelect</i> button to be turned ON if not, then set it disabled/greyed-out, to set <i>MultiSelect</i> property of the Listview to a fixed ON state.</li>
<br>And then, 
<li>functionally, allows clicking/selecting a listitem(SRName/DTName) to select all the listsubitems(DTName/TSNames) belonging to it.</li></ul>
It is a feature meant to help the user easily select townships just by clicking the one item above in its hierarchy.

### 1.2.4 ToggleButton - Tree
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_TV.png" width="80%" height="80%"/>

_Tree_ button expands the _Townships List_ window to show the tree/hierarchical relationship between townships and districts and state/regions.\
It also makes visible a number of buttons to help with the visual aspects of the treeview.

### 1.2.4.1 ToggleButton - Serial
This button hides/shows the serial numbers in front of the nodes in the TreeView.<br>
The _Serial_ numbers were meant to help with the count of Districts/Townships under each State/Region.

### 1.2.4.2 ToggleButton - PCode
This button functions the same as [PCode](https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#125-togglebutton---pcode).<br>
It just shows or hide the PCode associated with each place name in this map tool.

### 1.2.4.3 Label - Name
This label is just to let the user know the ordered location of treeview node's name aka placename in the caption of the node like SerialNumber.PCode.Name or SerialNumber.Name.PCode which can be switch upon double-clicking the label.<br>
This feature was added because to some users who care about visual appeal, since placing the PCode in front of the place name may arrange the captions better as the PCodes have a fixed width compared to place-name-lengths.

### 1.2.4.4 ToggleButton - Sums
_Sums_ button was meant to be used to show/hide the count/sum of lower structures under each administrative division.<br>
It was set to be controlled using a toggle because showing this information may be a nuisance to some users.

### 1.2.4.5 ToggleButton - ExpandAll
This button determins whether all the treeview nodes or only the selected one(s) will be expanded or not.

### 1.2.4.6 Labels - SR/DT/TS and related labels
These labels function like [those Labels](https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#1219-labels---shpnameshpgrped-and-corresponding-2-labels).

### 1.2.5 ToggleButton - MultiSelect
The function of this button, is, to turn ON/OFF the ListView's multiselect option and allows using Ctrl+Click or Shift+Click thus enabling selection of multiple listitems.

### 1.2.6 ToggleButton - PCode
<!--[PCodes](http://www.themimu.info/place-codes)-->
This button is meant for showing or hiding PCodes associated with each State/Region(SR), District(DT) or Township(TS).\
<a href="http://www.themimu.info/place-codes" target="_blank" rel="noopener noreferrer">PCodes</a> are Place Codes, intended for indexing places in Myanmar and maintained and used primarily by the <a href="http://themimu.info/" target="_blank" rel="noopener noreferrer">MIMU</a>.

I believe that the general/everyday users do not require this field which is the reason it was set to be controlled by a toggle button.
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_PCode_Combined.png" width="100%" height="100%"/>
<!--Myanmar Information Management Unit ([MIMU](http://themimu.info/ target="_blank" rel="noopener noreferrer")).\-->
<!--![ListView PCode](images/LV_SRDTTS_PCode_Combined.png)-->
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_PCode_Combined.png" width="1450" height="655"/>-->

When I started coding this project, I thought they are important and necessary as Unique Primary Keys,\
however, after the ?4th iteration/incarnation of this project, I realized that this is not entirely true.\
Thus I shall probably stop using them if I ever have to rewrite the code later.

### 1.2.7 CommandButton - Commit
The <i>Commit</i> button was so named, like before, for lack of a better name, at the time of coding.\
In a sense, it commits what's selected in the township list to a new collection (not a VBA collection type).\
It opens a new window showing <i>Committed Selections</i> which shows all selected items from the listview, which can be further processed as per user desire.\
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Commit.png" width="80%" height="80%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Commit.png" width="1040" height="492"/>-->
<!--![ListView Commit](images/LV_SRDTTS_Commit.png)-->
In the photo, there are 5 listitems selected but in the Committed Selections window, there are 6 listitems because the first item was already committed before selecting 5 listitems.\
Further info on Committed Selections window shall be discussed in their own section.

### 1.2.8 CommandButton - CommitAll
This button simply commit all 330 townships(in other words, the whole country) into Committed Selection Window for further processing.

### 1.2.9 CommandButton - Select from Range
This button was meant to allow selection of listitems in the listview based on a selection made on a worksheet range.\
It is similar to _Load fr Range_ button on Exported Selections window but only for selection purposes without actually loading the WorkSheet range data into the Committed Selections window.\
At the time of writing this wiki, it is not yet implemented.

### 1.2.10 ToggleButton - Tables
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Exported_Selections.png" width="70%" height="70%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Exported_Selections.png" width="877" height="474"/>-->
<!--![ListView Exported Selections](images/LV_SRDTTS_Exported_Selections.png)-->

This button was named as _Tables_ because it shows the _Exported Selections_ window which contains the list of _Tables_ in the WorkSheet Ranges that were exported from the _<b>EXPORT</b>_ button under the frame _toSheet_ on _[Committed Selections](https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#126-commandbutton---commit)_ window.<br>
Further info on the _Exported Selections_ window shall be presented in its own section.

### 1.2.11 Frame - Map
This frame was there to be a place holder for the following 3 CheckBoxes.<br>
1. <b>Show</b><br>
  -Changes the visibility of the map and enables/disables the remaining 2 CheckBoxes.<br>
  -Also changes the visibility of _MoveMap_ button and the frame _Shape_ - containing _Details_ and _Identify_ buttons with the latter still disabled until the _Select_ CheckBox was checked.<br>
2. <b>Identify</b><br>
  -Allows visual identification, of the clicked listitem:Township in the _Townships List_, as represented by a green shape in the map.<br>
  -It still does not allow direct selection of a shape using mouse.<br>
3. <b>Select</b><br>
  -Allows a single map shape to be selected.<br>
  -Also enables the _Identify_ Toggle Button.

### 1.2.12 ToggleButton - MoveMap
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MoveMap.png" width="60%" height="60%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MoveMap.png" width="808" height="715"/>-->
<!--![ListView Shapes Details](images/LV_SRDTTS_MoveMap.png)-->

This button is not visible unless the _Show_ CheckBox under the frame _Map_ was checked.<br>
Shows the _MoveMap_ window which can be used to move the Map window around the screen as the _Map_ was locked down under normal user conditions to prevent accidental changes to map shapes.<br>
Further info on _MoveMap_ window shall be available under its own section.

### 1.2.13 Frame - Shape
Only visible after the _Show_ CheckBox under the frame _Map_ was checked.<br>
Container for the ToggleButtons:
1. <a href="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#1213-togglebutton---details" target="_blank" rel="noopener noreferrer">Details</a> 
2. <a href="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#1214-togglebutton---identify" target="_blank" rel="noopener noreferrer">Identify</a> 

### 1.2.14 ToggleButton - Details
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Shapes_Details.png" width="90%" height="90%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Shapes_Details.png" width="1165" height="481"/>-->
<!--![ListView Shapes Details](images/LV_SRDTTS_Shapes_Details.png)-->

Opens the _Shapes Details_ window which contains detailed information about the msoFreeform/msoGroup shapes representing different townships.<br>
As can be seen in the photo, some of the shapes were grouped with differing number of group members with some containing more than a hundred members.\
If and when _Details_ button is turned to ON state, detailed information of the shape corresponding to the selected listitem in the _Townships List_ will get selected in _Shapes Details_ window.<br>
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Identify_Details.png" width="100%" height="100%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Identify_Details.png" width="1492" height="697"/>-->
<!--![ListView Shapes Identify Details](images/LV_SRDTTS_Identify_Details.png)-->

If <a href="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/wiki/Townships-List#1214-togglebutton---identify">_Identify_</a> button is also turned ON when _Details_ was ON, the shape corresponding to the selected item:Township in _Townships List_ will be colored green and the _Shapes Details_ window will also show that shape's detailed information.

### 1.2.15 ToggleButton - Identify
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Select_Identify.png" width="100%" height="100%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Select_Identify.png" width="1489" height="731"/>-->
<!--![ListView Shapes Select Identify](images/LV_SRDTTS_Select_Identify.png)-->

Please note here that, _Identify_ button is enabled only if _Select_ checkbox under frame _Map_ was selected.<br>
Opens the Shapes Details window if not opened yet, and if and when a shape was selected on the map using mouse.<br>
This feature is different from the _Identify_ checkbox under the frame _Map_, in that this will allow selection of township shapes in the _Map_ window.<br>
And if _Identify_ button were turned ON, the corresponding shape's detailed information will be selected in the _Shapes Details_ window.

### 1.2.16 Label - Opacity
This is just a label to identify the following label as Opacity Percent.<br>
Double-clicking on this label resets the _Opacity_ to 100%.

### 1.2.17 Label - Opacity %
This label shows the current opacity % of _Townships List_ as set by the opacity slider below it.<br>
The _Opacity_ set here can be transferred to the _Selected Items_ listview and treeview.<br>
Double-clicking on this label resets the _Opacity_ to 100%.

### 1.2.18 Slider - Opacity
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Opacity_Sample.png" width="60%" height="60%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_Opacity_Sample.png" width="946" height="923"/>-->
<!--![ListView Shapes Select Identify](images/LV_SRDTTS_Opacity_Sample.png)-->

Changes the opacity of the _Townships List_ window and _Selected Items_ listview and treeview.<br>
_Opacity_, if set below 51%, will cause red color changes in the labels _Opacity_ and _Opacity%_ to warn the user and to aid in resetting it back to 100%, by double-clicking.<br>
As a side note, attached image also shows that the _PCode_ was selected to be shown on the _Selected Items_ window.<br>
Even though the idea of semi-opaque windows may seem gimmicky to some, it was meant as a feature to help check the data with map shapes to improve user experience if the _Map_ covers some areas of the WorkSheet underneath.

### 1.2.19 Labels - SR/DT/TS and corresponding 3 labels
These labels show how many townships/districts/state/regions were selected in the listview.<br>
Unless _MultiSelect_ is turned on, they will show the names but once _MultiSelect_ is ON, they will show only the counts of the selected townships/districts/state/region.

### 1.2.20 Labels - shpName=/shpGRPed and corresponding 2 labels
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_PCode_NoShapesDetails.png" width="60%" height="60%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_PCode_NoShapesDetails.png" width="854" height="716"/>-->
<!-- ![ListView Shapes MouseOver NoShapesDetails](images/LV_SRDTTS_MouseOver_PCode_NoShapesDetails.png) -->
<!--![ListView Shapes MouseOver NoShapesDetails](/images/LV_SRDTTS_MouseOver_PCode_NoShapesDetails.png)-->
<!-- <img src="images/LV_SRDTTS_MouseOver_PCode_NoShapesDetails.png" width="600" height="500"/> -->

The label _shpName=_ is there to identify whether PCodes or PNames (as in Place Names aka township names) are used as shapes' names, at any given time.<br>
As shown in the photo above, when the mouse cursor is hovered over a shape, the PCode that is set as it's name (at that moment, _shapeNames=PCode_) is shown in a toast-like-small-window as <img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_PCode_Cropped.png" width="8%" height="8%"/>.<br>
***
However, the shapes' names can be changed from being PCodes to-and-from PNames (township names) using the _shpName=_ button on _Shapes Details_ window, to become <img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_TSName_Cropped.png" width="8%" height="8%"/>.<br>
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_PCode.png" width="100%" height="100%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_PCode.png" width="1554" height="732"/>-->
<!--![ListView Shapes MouseOver PCode](images/LV_SRDTTS_MouseOver_PCode.png)-->

This is important if and when shape-mouse-over-name feature is activated by toggling the _MouseOver_ button.<br>
In the photo below, the _shapeNames=_ now becomes _PName_ to reflect the current state of _shapeNames_ as the corresponding button _shpName=_ button on _Shapes Details_ window got toggled to _ON_.<br>
<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_TSName.png" width="100%" height="100%"/>
<!--<img src="https://github.com/NLYinMaung/Choropleth-Map-of-Myanmar/blob/main/images/LV_SRDTTS_MouseOver_TSName.png" width="1536" height="732"/>-->
<!--![ListView Shapes MouseOver TSName](images/LV_SRDTTS_MouseOver_TSName.png)<br>-->

The default system behaviour if/when mouse cursor is hovering over a shape, it's name will be shown in a toast-style small dialog window.<br>
As of now and as far as I know, this mouse-over-shape-show-shape-name event cannot be disabled nor handled by us mortals.<br>
But, I also know that there is no guarantee that this is going to be the case forever.<br>

In the _Shapes Details_ window, there is a button named _MouseOver_ which is actually an attempt to mimic the system feature stated above to try to identify the shape under mouse cursor.<br>
When it comes to this feature, because of the nature of the code behind the default system mouse-over-shape-show-shape-name event-handler, I have to employ an event class which uses _<b>index</b>_ of the shape rather than the name of the shape, because it's the only information exposed in that event.<br>

If/When the mouse cursor hovers over a grouped shape, all kinds of havoc break lose because the shape index of a member shape inside of a grouped shape now gonna have the same index of a msoFreeform shape and the msoFreeform shape's index will now show up in place of the group member shape's.<br>
That is the reason behind checking the current shapename being PCode/PName(as in place name) and behind the rationale of making sure whether shapes are grouped or not.<br>
For that reason, _shpGRPed_ is used to identify whether some of the shapes are grouped as msoGroup or all of the shapes are ungrouped msoFreeforms.<br>
