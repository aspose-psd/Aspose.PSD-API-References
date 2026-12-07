---
title: GradientFillSettings Class
type: docs
weight: 50
url: /python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradientfillsettings/
---

**Summary:** Base gradient definition class. It contains common properties for both types of gradient (Solid and Noise).

**Module:** [aspose.psd.fileformats.psd.layers.fillsettings](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/)

**Full Name:** aspose.psd.fileformats.psd.layers.fillsettings.GradientFillSettings

**Inheritance:** IFillSettings, IGradientFillSettings, BaseGradientFillSettings

**Aspose.PSD Version:** 26.11

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [GradientFillSettings()](#GradientFillSettings__1) | Initializes a new instance of the GradientFillSettings class |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| align_with_layer | bool | r/w | Gets or sets a value indicating whether [align with layer]. |
| angle | double | r/w | Gets or sets the angle. |
| color | [Color](/psd/python-net/aspose.psd/color) | r/w |    |
| color_points | [IGradientColorPoint[]](/psd/python-net/aspose.psd.fileformats.psd.layers/igradientcolorpoint) | r/w |    |
| dither | bool | r/w | Gets or sets a value indicating whether this [GradientFillSettings](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradientfillsettings/) is dither. |
| fill_type | [FillType](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/filltype) | r | The fill type. |
| gradient_mode | [GradientKind](/psd/python-net/aspose.psd.fileformats.psd.layers.gradient/gradientkind/) | r/w |    |
| gradient_name | string | r/w |    |
| gradient_type | [GradientType](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradienttype) | r/w | Gets or sets the type of the gradient. |
| horizontal_offset | double | r/w | Gets or sets the horizontal offset in percentage. |
| interpolation | short | r/w |    |
| reverse | bool | r/w | Gets or sets a value indicating whether this [GradientFillSettings](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradientfillsettings/) is reverse. |
| scale | int | r/w | Gets or sets the normalized gradient scale (in percent) |
| transparency_points | [IGradientTransparencyPoint[]](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/igradienttransparencypoint) | r/w |    |
| vertical_offset | double | r/w | Gets or sets the vertical offset in percentage. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add_color_point()](#add_color_point__1) |    |
| [add_transparency_point()](#add_transparency_point__2) |    |
| [generate_lfx_2_resource_nodes()](#generate_lfx_2_resource_nodes__3) |    |
| remove_color_point(point) |    |
| remove_transparency_point(point) |    |


### Constructor: GradientFillSettings() {#GradientFillSettings__1}


```
 GradientFillSettings() 
```

Initializes a new instance of the GradientFillSettings class

### Method: add_color_point() {#add_color_point__1}


```
 add_color_point() 
```

  

**Returns**

| Type | Description |
| :- | :- |
| [GradientColorPoint](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradientcolorpoint) |  |


### Method: add_transparency_point() {#add_transparency_point__2}


```
 add_transparency_point() 
```

  

**Returns**

| Type | Description |
| :- | :- |
| [GradientTransparencyPoint](/psd/python-net/aspose.psd.fileformats.psd.layers.fillsettings/gradienttransparencypoint) |  |


### Method: generate_lfx_2_resource_nodes()  [static] {#generate_lfx_2_resource_nodes__3}


```
 generate_lfx_2_resource_nodes() 
```

  

**Returns**

| Type | Description |
| :- | :- |
| System.Collections.Generic.List<Aspose.PSD.FileFormats.Psd.Layers.LayerResources.OSTypeStructure> |  |


