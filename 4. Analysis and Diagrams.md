Analysing the structure and calculating diagrams are covered in this tutorial.

> **Make sure your structure can be analysed before continuing further. Samrachana uses Direct Stiffness Method to solve structures.**

- [Analysing Structure](#analysing-structure)
- [Possible Reasons for Error](#possible-reasons-for-error)
- [The Analysis Result](#the-analysis-result)
- [Calculating Diagrams](#calculating-diagrams)

### Analysing Structure

If the structure is solvable, you can analyse it using `analyse` tool with keyboard shortcut `,`. After clicking `Analyse Structure` button, the structure is analysed with your set configutation. The result is displayed in tabular form in `Analysis Result` view.

![analyse form](assets/analyse_form.png)  
_Image: Configuration for solving structure_

You can solve the structure as either `frame` or `truss` and seldom both.

The `inextensible` option is to be unchecked for `frame` whose flexural members are also extensible resulting `6 dofs` per member (`6x6` stiffness matrix). If you solve the structure as `truss`, this option is ignored.

Unchecking `simplify` doesn't reduce curved segments to miniature lines, and treats them as a single linear segments. Also, supports with location other than nodes will be ignored altogether. So, you should always leave `simplify` checked. Checking it even when not necessary causes no problem at a cost of little more resources (time and memory).

The `Accuracy` is the degree to which curved segments are broken into linear segments. For example accuracy of `0.995` means a curved segment is broken into smaller linear segments until the combined length of all those semgents is at least equal to `0.995` of the length of curved segment.

### Possible Reasons for Error

If the analysis succeeds, you will see result in `Analysis Result` view, and the application switches to `two-vertical` layout. However, if it fails, you will see a message saying `Request failed with status code xxx` in status bar. The error code is most probably `400`.  
_If it is anything else, it is entirely my fault, and you can post it in discussion forum._

This means some problem with your structre or configuration. Some possible reasons are:

- The supports are not properly located, or are not enough.
- Your structure can not be solved for set configuration. For example, a `frame` can not be solved as a `truss`.

Even when the structure is solved, you may not see results as expected. One possible reason is that some loads are parented to different segments.

> **When you edit a segment with children loads, the parents are NOT updated.**

### The Analysis Result

The result is displayed in tabular format with self explanatory labels. Note that, the nodes are referenced with numbers instead of coordinates for convenience. You can switch between `Reactions`, `Actions` and `Responses` as required.

![analysis result](assets/analysis_result.png)
_Image: Analysis Result in Two-Vertical Layout_

The `Reactions` table gives global reactions (Forces and Moments) for the structure as a whole while `Actions` and `Responses` are local values for segments between nodes. For example, the `Axial Force`, `Shear Force` and `Bending Moment` for a segment between node `3` and `4` can be found in two consecutive rows with nodes `3` and `4`.

### Calculating Diagrams

Once the structure is solved, diagrams can be caculated by `diagrams` tool with keyboard shortcut `.` User can selectively calculate the diagrams required, although by default every one of them is checked. If there is no error, the diagrams can be interacted with in `Vector Diagrams` view.

![diagrams form](assets/diagrams_form.png)  
_Image: Options to check required diagrams before calculating them_

> The diagrams are called `vector diagrams` because they are aligned with segments they are for and thus require four coordinates instead of two to represent a point.

![vector diagrams](assets/vector_diagrams.png)  
_Image: Vector Diagrams in Three-Horizontal Layout_
