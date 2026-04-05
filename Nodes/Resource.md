# Behavior Tools For Unity Resource Nodes

A series of nodes that allow you to interact with other resources in the project or scene.

**Note**: Many of the nodes in the Action/Resource category are acutally provided by Unity directly through the behavior package. This documentation only includes the nodes that Behavior Tools for Unity adds to the resource category. To see the nodes that came with Unity's Behavior package itself see unity's own documentation: https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/node-types.html.

Categories
---
* [Text](#text)
* [Text Mesh Pro](#text-mesh-pro)
* [Slider](#slider)

## Text
All these nodes can be found in the category `Action/Resource/Text`

|Name|Summary|
|---|---|
|**Set Text**|Sets the text of the provided text component to the provided string.|
|**Set Text To Asset**|Sets the text of the provided text component to the content of the provided text asset.|
|**Set Text Font Size**|Sets the font size of the provided text component to the provided size integer.|
|**Set Text Font Style**|Sets the font style of the provided text component to the provided style.|
|**Set Text Line Spacing**|Sets the line spacing of the provided text component to the provided spacing float.|
|**Set Text Alignment**|Sets the alignment of the provided text component to the provided enum value.|
|**Set Text Align by Geometry**|Sets whether the provided text component should align by its geometry.|
|**Set Text Horizontal Overflow**|Sets the horizontal overflow mode of the provided text component.|
|**Set Text Vertical Overflow**|Sets the vertical overflow mode of the provided text component.|
|**Set Text Color**|Sets the color of the provided text component to the provided color.|
|||

## Text Mesh Pro
All these nodes can be found in the category `Action/Resource/Text Mesh Pro`

|Name|Summary|
|---|---|
|**Set TMP Text**|Sets the text of the provided text mesh pro text component to the provided string.|
|**Set TMP Font Size**|Sets the font size of the provided text mesh pro text component to the provided size float.|
|**Set TMP Font Style Toggles**|Sets whether the selected font style is toggled on or off for the provided text mesh pro text component.|
|**Set TMP Auto Size**|Sets whether the provided text mesh pro text component should automatically set its size, with more settings for auto sizing available in the inspector.|
|**Set TMP Color**|Sets the vertex color of the provided text mesh pro text component to the provided color.|
|**Set TMP Spacing Option**|Sets the selected spacing option of the provided text mesh pro text component to the provided float value.|
|**Set TMP Horizontal Alignment**|Sets the horizontal alignment of the provided text mesh pro text component to the provided enum value.|
|**Set TMP Vertical Alignment**|Sets the vertical alignment of the provided text mesh pro text component to the provided enum value.|
|**Set TMP Wrapping Mode**|Sets the text wrapping mode of the provided text mesh pro text component to the provided enum value.|
|**Set TMP Overflow**|Sets the overflow mode of the provided text mesh pro text component to the provided enum value.|
|**Set TMP Mapping**|Sets the mapping mode of the provided text mesh pro text component’s provided axis to the provided enum value.|
|||

## Slider
All these nodes can be found in the category `Action/Resource/Slider`

|Name|Summary|
|---|---|
|**Set Slider Value**|Sets the provided slider’s value to the provided value.|
|**Get Slider Value**|Sets the provided variable to the provided slider’s value.|
|**Set Slider Min**|Sets the provided slider’s minimum value to the provided value.|
|**Set Slider Max**|Sets the provided slider’s maximum value to the provided value.|
|**Set Slider Direction**|Sets the provided slider’s direction (such as left to right or right to left).|
|**Set Slider Whole Numbers Toggle**|Sets whether the provided slider’s values should be whole numbers only. |
|||