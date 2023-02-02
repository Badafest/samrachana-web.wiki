## Modeling <!-- omit in toc -->

Adding, Editing and Deleting segments, supports and loads are covered in this tutorial.

> **Make sure you can see a number aligned left and a message reading `socket connected successfully` aligned center on the status bar.**

> **Set default material, section, units for force, length and temperature, and desired precision from status bar before begining to model your structure**

> **While setting coordinates by clicking on the Structure View, holding `Ctrl` key snaps to grid points.**

- [Adding Segment](#adding-segment)
- [Adding Support](#adding-support)
- [Adding Load](#adding-load)
- [Editing and Deleting](#editing-and-deleting)

### Adding Segment

Segment can be added by using one of `line`, `arc` or `quad` tools. Shortcuts for these tools are `l`, `a` and `q` respectively.

![segment tools](assets/segment_tools.png)  
_Image: Tools to add segment in the toolbar_

Once these tools are active, a form appears on the right side bar, where inputs are to be given. Once the form is submitted by pressing `Add Segment` button, the segment is plotted and is editable via `Members` view.

> **A Segment is added only if it has unique name, non zero length, and the points are not collinear for curves.**

> **It is better to name the segment in a way to recognize it. For example, if you are modeling a beam that is labelled "AB" or "12" in print, name it "AB" or "12" in samrachana as well.**

> **Coordinates can also be clicked on Structure View, but once all coordinates are clicked (2 for line, 3 for curves) the form is submitted. So, please adjust `type`, `name`, `material` and `section` _before clicking coordinates_**.

### Adding Support

Support can be added by using one of `fixed`, `hinge`, `roller`, `internal_hinge`, `node`, or `custom` tools. Shortcuts for these tools are `f`, `h`, `r`, `i`, `n`, `c` respectively.

> **Load cannot be added if there is no segment in the structure**

![support tools](assets/support_tools.png)  
_Image: Tools to add support in the toolbar_

Note that, the location of support can be snapped to a segment by selecting a segment in `Snap To` option.

The `normal` refers to direction of vertical force resisted by the support. To slant a support `D` degrees **anticlockwise from positive X-axis** set the normal to `D` degrees. The normal vector (a unit vector) is shown just below the normal angle.

The `settlement` fields correspond to support being displaced by `X`, `Y` and `Theta` amount in positive X, positive Y and anticlockwise directions respectively.

> **Just like in segment, coordinates can be clicked on Structure View for location, but once clicked, the form is submitted.**

### Adding Load

Load can be added to a `parent segment` by using one of `moment`, `point`, `udl`, `uvl`, `parabolic`, `cubic`, `misfit` or `temperature` tools. Shortcuts for these tools are `m`, `p`, `u`, `v`, `w`, `z`, `s` and `t` respectively.

> **Load cannot be added if there is no segment in the structure**

![load tools](assets/load_tools.png)  
_Image: Tools to add load in the toolbar_

Note that, the coordinates of load are snapped to parent segment. So, select parent segment appropriately. Even point loads and moments are required to be children of some segment.

Also, `peak value` of load may mean different things depending on type of load. For point load and moment, it is simply the load value (force and moment respectively). For temperature, it is difference in temperature. For misfit it is length to fit. For others it is peak value in Force per unit length.

The `normal` refers to direction in which the load is applied. `90` degrees corresponding to `0, 1` is vertically upwards and `0` degrees corresponding to `1, 0` is horizontally rightwards. Note that a load with peak value `P` and normal `N` degrees is same as a load with peak value `-P` and normal `-N` degrees.

> **Just like in segment or support, coordinates can be clicked on Structure View, but once all required coordinates are clicked, the form is submitted.**

### Editing and Deleting

Once members are added to the structure, their numbers are updated in status bar.

![members number](assets/members_no.png)  
_Image: Members number as shown in status bar aligned right_

For editing and deleting, `select` tool with shortcut `x` is used. Once this tool is active, members can be selected by **clicking on a point inside or in the periphery of bounding rectangle**. When a member is selected, a form appears on the right side bar that allows for editing or deleting selected member.

> Coordinates cannot be set by clicking, as this attempts to select another member.

> This selection feature only allows for selecting upto two overlapped members. So, it is better to use `Members` view in `Two Horizontal` layout. (second in `Layout Options`)

> To undo a delete operation, simply click on edit button. But once the form is closed, delete operation can not be undone.

Alternatively, Members View allows more flexible editing of members. In this view, the edit and delete form can be opened for respective member by clicking on the edit button (the one aligned right to member name with pencil icon)

![editing layout](assets/two_hz_layout.png)  
_Image: Two-Horizontal Layout with flexible editing and deleting_

> To see a member's properties, click on its name to expand the list. The segment properties except coordinates and names can be edited on the members view itself.

![editing segment properties](assets/segment_edit.png)  
_Image: Segment properties can be edited on the Members View itself_
