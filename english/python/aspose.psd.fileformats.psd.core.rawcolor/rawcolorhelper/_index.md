---
title: RawColorHelper Class
type: docs
weight: 30
url: /python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolorhelper/
---

**Summary:** Raw Color Helper Class helps to create RawColor faster, using predefined channel metadata

**Module:** [aspose.psd.fileformats.psd.core.rawcolor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/)

**Full Name:** aspose.psd.fileformats.psd.core.rawcolor.RawColorHelper

**Aspose.PSD Version:** 26.11.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [RawColorHelper()](#RawColorHelper__1) | Initializes a new instance of the RawColorHelper class |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [create_argb_16_bit_color(a, r, g, b)](#create_argb_16_bit_color_a_r_g_b_1) | Creates a 16-bit per channel ARGB color. |
| [create_argb_8_bit_color(a, r, g, b)](#create_argb_8_bit_color_a_r_g_b_2) | Creates an 8-bit per channel ARGB color. |
| [create_argb_8_bit_color(drawing_color)](#create_argb_8_bit_color_drawing_color_3) | Creates an 8-bit per channel ARGB color from Drawing.Color |
| [create_cmyk_16_bit_bit_color(c, m, y, k)](#create_cmyk_16_bit_bit_color_c_m_y_k_4) | Creates a 16-bit per channel CMYK color. |
| [create_cmyk_8_bit_color(c, m, y, k)](#create_cmyk_8_bit_color_c_m_y_k_5) | Creates an 8-bit per channel CMYK color. |


### Constructor: RawColorHelper() {#RawColorHelper__1}


```
 RawColorHelper() 
```

Initializes a new instance of the RawColorHelper class

### Method: create_argb_16_bit_color(a, r, g, b)  [static] {#create_argb_16_bit_color_a_r_g_b_1}


```
 create_argb_16_bit_color(a, r, g, b) 
```

Creates a 16-bit per channel ARGB color.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| a | int | The alpha component value (0-65535). |
| r | int | The red component value (0-65535). |
| g | int | The green component value (0-65535). |
| b | int | The blue component value (0-65535). |

**Returns**

| Type | Description |
| :- | :- |
| [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) | A new [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) instance representing the ARGB color. |


### Method: create_argb_8_bit_color(a, r, g, b)  [static] {#create_argb_8_bit_color_a_r_g_b_2}


```
 create_argb_8_bit_color(a, r, g, b) 
```

Creates an 8-bit per channel ARGB color.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| a | System.Byte | The alpha component value (0-255). |
| r | System.Byte | The red component value (0-255). |
| g | System.Byte | The green component value (0-255). |
| b | System.Byte | The blue component value (0-255). |

**Returns**

| Type | Description |
| :- | :- |
| [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) | A new [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) instance representing the ARGB color. |


### Method: create_argb_8_bit_color(drawing_color)  [static] {#create_argb_8_bit_color_drawing_color_3}


```
 create_argb_8_bit_color(drawing_color) 
```

Creates an 8-bit per channel ARGB color from Drawing.Color

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| drawing_color | [Color](/psd/python-net/aspose.psd/color/) | The System.Drawing Color |

**Returns**

| Type | Description |
| :- | :- |
| [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) | A new [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) instance representing the ARGB color. |


### Method: create_cmyk_16_bit_bit_color(c, m, y, k)  [static] {#create_cmyk_16_bit_bit_color_c_m_y_k_4}


```
 create_cmyk_16_bit_bit_color(c, m, y, k) 
```

Creates a 16-bit per channel CMYK color.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| c | int | The cyan component value (0-65535). |
| m | int | The magenta component value (0-65535). |
| y | int | The yellow component value (0-65535). |
| k | int | The key (black) component value (0-65535). |

**Returns**

| Type | Description |
| :- | :- |
| [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) | A new [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) instance representing the CMYK color. |


### Method: create_cmyk_8_bit_color(c, m, y, k)  [static] {#create_cmyk_8_bit_color_c_m_y_k_5}


```
 create_cmyk_8_bit_color(c, m, y, k) 
```

Creates an 8-bit per channel CMYK color.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| c | System.Byte | The cyan component value (0-255). |
| m | System.Byte | The magenta component value (0-255). |
| y | System.Byte | The yellow component value (0-255). |
| k | System.Byte | The key (black) component value (0-255). |

**Returns**

| Type | Description |
| :- | :- |
| [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) | A new [RawColor](/psd/python-net/aspose.psd.fileformats.psd.core.rawcolor/rawcolor/) instance representing the CMYK color. |


