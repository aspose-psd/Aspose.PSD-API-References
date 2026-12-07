---
title: Class BevelEmbossEffect
second_title: Aspose.PSD for .NET API Reference
description: Aspose.PSD.FileFormats.Psd.Layers.LayerEffects.BevelEmbossEffect class. Represents the Adobe Photoshop bevel and emboss layer effect
type: docs
weight: 2310
url: /net/aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/
---
{{< psd/tize >}}
## BevelEmbossEffect class

Represents the Adobe® Photoshop® bevel and emboss layer effect.

```csharp
public class BevelEmbossEffect : ILayerEffect
```

## Properties

| Name | Description |
| --- | --- |
| [BlendMode](../../aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/blendmode/) { get; set; } | Gets or sets the highlight blending mode used by the effect. |
| [EffectType](../../aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/effecttype/) { get; } | Gets the type of the layer effect. |
| [IsVisible](../../aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/isvisible/) { get; set; } | Gets or sets a value indicating whether the effect is visible (enabled). |
| [Opacity](../../aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/opacity/) { get; set; } | Gets or sets the highlight opacity of the effect (0‑255). |

## Methods

| Name | Description |
| --- | --- |
| [GetEffectBounds](../../aspose.psd.fileformats.psd.layers.layereffects/bevelembosseffect/geteffectbounds/)(Rectangle, int) | Calculates the bounds of the pixels affected by the effect based on the layer bounds and global lighting angle. |

## Examples

The following code demonstrates the BevelEmboss effect.

```csharp
[C#]

string sourceFile = "file.psd";
string outputFilePng = "output.png";

using (var psdImage = (PsdImage)Image.Load(sourceFile, new PsdLoadOptions { LoadEffectsResource = true }))
{
    var bevelEmbossEffect = psdImage.Layers[1].BlendingOptions.Effects[0] as BevelEmbossEffect;

    bevelEmbossEffect.Opacity = 0;
    bevelEmbossEffect.BlendMode = BlendMode.DarkerColor;

    var imageOptions = new PsdOptions(psdImage);
    psdImage.Save(outputFilePng, new PngOptions { ColorType = PngColorType.TruecolorWithAlpha });
}
```

### See Also

* interface [ILayerEffect](../ilayereffect/)
* namespace [Aspose.PSD.FileFormats.Psd.Layers.LayerEffects](../../aspose.psd.fileformats.psd.layers.layereffects/)
* assembly [Aspose.PSD](../../)


