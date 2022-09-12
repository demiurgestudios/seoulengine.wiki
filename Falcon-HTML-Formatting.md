Falcon uses a minimal subset of HTML for text formatting, with some variation. Equivalent XHTML is also supported. In particular:
* Tag names are case insensitive (`<p>` or `<P>`).
* Attribute names are case insensitive (`<font face=...>` or `<font Face=...>`).
* Values can be single quoted, double quoted, or unquoted (as long as the value does not contain whitespace, `/`, or `\`):
  * For example, `<font size=35>`, `<font size='35'>`, or `<font size="35">`.
* The slash is optional for self terminating tags (e.g. `<br>` or `<br/>` and `<img>` or `<img/>` and `<vertical_centered>` or `<vertical_centered/>`).

# Tags and Attributes
## `<a>`
Hyperlink.

| Attribute | Description  |
| :-------- | :----------- |
| `<href>`  | URL of the hyperlink |
| `type`    | Custom string, allow for special handling. |

## `<b></b>`
Sets the font to **bold** between the start and end tags. The appearance of bold is project specific and defined by [`"Fonts"`](https://github.com/demiurgestudios/seoulengine/blob/main/App/Data/Config/gui.json#L12) in `gui.json`.

## `<br>`
Insert a newline.

## `<font></font>`
Apply formatting to the active font between the start and end tags.

| Attribute | Description  |
| :-------- | :----------- |
| `color`   | Text color (top and bottom) |
| `color_top` | Text top color only |
| `color_bottom` | Text bottom color only |
| `effect` | Apply a [Text Effect](<Text Effects>) from [TextEffectSettings.json](https://github.com/demiurgestudios/seoulengine/blob/main/App/Data/Config/TextEffectSettings.json) |
| `face` | Font face (e.g. `"Flexo"`) |
| `letterSpacing` | Horizontal gap between characters |
| `size` | Vertical height of characters |

## `<i></i>`
Sets the font to *italic* between the start and end tags. The appearance of bold is project specific and defined by [`"Fonts"`](https://github.com/demiurgestudios/seoulengine/blob/main/App/Data/Config/gui.json#L12) in `gui.json`.

## `<img>`
Insert an image.

| Attribute | Description  |
| :-------- | :----------- |
| `align` | `top`, `middle`, `bottom`, `left`, `right` |
| `height` | Image height in pixels |
| `hoffset` | Horizontal offset in pixels |
| `hspace` | Horizontal margin in pixels |
| `src` | URL to image (SWF library name or `content://` URL)
| `voffset` | Vertical offset in pixels |
| `vspace` | Vertical margin in pixels |
| `width` | Image width in pixels |

## `<p></p>`
Applies paragraph formatting to text between the start and end tags. A newline is implicitly inserted at `</p>`.

| Attribute | Description  |
| :-------- | :----------- |
| `align` | `left`, `center`, `right` |

## `<vertical_centered>`
The entire text field becomes vertically centered.

## `<vertically_centered>`
Alias of `<vertical_centered>`.

# Notes
* In contrast with the stock SWF runtime and [Iggy](http://www.radgametools.com/iggy.htm), the default values of `<img hspace=...>` and `<img vspace=...` are 0 (they are 8 by default in the stock runtime and Iggy).
