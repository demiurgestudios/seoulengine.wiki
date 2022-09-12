Text effects are advanced styling that can be applied to chunks of text. Text effects are defined globally in [TextEffectSettings.json](https://github.com/demiurgestudios/seoulengine/blob/main/App/Data/Config/TextEffectSettings.json).

Settings must be added manually to the `TextEffectSettings.json` file. Once added, they can be modified with the Seoul Engine Developer UI.

# Settings
* `Color Defaults`
  * `Color`: overrides the default base color.
  * `ColorTop`: overrides the default top color (of a gradient).
  * `ColorBottom`: overrides the default bottom color (of a gradient).
* `Shadow`
  * `Enable`: when enabled, adds a drop shadow.
  * `Blur`: amount of blur to apply to the drop shadow.
  * `Color`: color of the drop shadow.
  * `Offset`: x/y offset of the drop shadow relative to the main text face.
  * `Outline Width`: the thickness of the outline of the drop shadow. With an offset of 0, this effectively turns a shadow into an outline.
* `Extra Outline`: identical to Shadow, but can be used in addition to Shadow. Useful if you want a shadow and an outline on the same text chunk.
* `Detail`
  * `Enable`: when enabled, adds a face/detail texture to the text.
  * `Mode`:
    * `Word`: the face texture is stretched across the text chunk.
    * `Character`: the face texture is stretched across each individual character/glyph.
  * `Stretch Mode`:
    * `Stretch`: the face texture is stretched without consideration of aspect ratio. The texture will not be tiled because it will stretch to fill the space.
    * `FitWidth`: the face texture is stretched horizontally with a vertical scale adjusted to maintain the aspect ratio of the texture. The texture will be tiled vertically if it does not fill the space.
    * `FitHeight`: the face texture is stretched vertically with a horizontal scale adjusted to maintain the aspect ratio of the texture. The texture will be tiled horizontally if it does not fill the space.
  * `Offset`: x/y offset of the face texture. Fixed/static. Offset is in texture coordinates (values are on [-1, 1]).
  * `Speed`: x/y speed. Animates the texture. Speed is in Flash pixels (e.g. a reasonable value might be +-100).
  * `FilePath`: the texture to apply as a [Detail Texture](#detail-textures).

# Detail Textures
Note that, unlike other UI textures used in Seoul Engine, detail textures should be fully opaque and each dimension should be power of 2. Detail textures are repeated/tiled and this tiling will contain errors if these requirements are not met. Power of 2 dimensions are: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, and 2048.