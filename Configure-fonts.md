> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/output-formats/fonts/configure-fonts/](https://epplussoftware.com/docs/output-formats/fonts/configure-fonts/)**. The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

**When EPPlus renders text to an image-based format it needs to measure and shape the text using real font data. This applies to the HTML/SVG and PDF exports. EPPlus ships with sensible defaults and a built-in fallback chain, so in most cases you don't need to configure anything — but when you do, `Workbook.ConfigureFonts` lets you control where fonts are loaded from and how missing fonts and glyphs are handled.**

Font configuration is applied **per workbook** and must be set **before** you export. It does not affect any other workbook or any global state.

### Default behaviour

If you never call `ConfigureFonts`, EPPlus resolves fonts like this:

* The operating system's standard font directories are searched.
* If a requested font can't be found, EPPlus walks its built-in fallback chains, and, as a last resort, falls back to the embedded **Archivo Narrow** font.
* Emoji and mathematical symbols are always served by the bundled **Noto Emoji** and **Noto Math** fonts.

This guarantees that a missing font never causes the **export itself** to fail — there's always some font for EPPlus to fall back on. It does **not**, however, guarantee that the resulting text is legible.

Archivo Narrow, EPPlus's ultimate fallback, only covers Latin-style scripts, and EPPlus doesn't bundle fonts for every writing system — large scripts like CJK (Chinese, Japanese, Korean) aren't included out of the box. So Latin text always renders as legible text, though possibly not in the originally requested font, while text in unsupported scripts renders with missing-glyph boxes (.notdef) instead. The export itself still succeeds either way — it's the visual fidelity that varies.

To render text in scripts like CJK, make sure an appropriate font is available — either installed on the machine or supplied through `FontDirectories` — and configure a [per-script fallback](#per-script-fallback) if needed.

### Configuring fonts

Call `ConfigureFonts` on the workbook and mutate the configuration inside the callback. The example below adds a custom font directory and turns off the system font search, so that only your directory is used:

```csharp
using var package = new ExcelPackage();
package.Workbook.ConfigureFonts(cfg =>
{
    cfg.FontDirectories.Add(@"C:\MyFonts");
    cfg.SearchSystemDirectories = false;
});

// ...add drawings/charts, then export
```

The changes you make inside the callback are applied as a single transaction — when the callback returns, the font resolver is rebuilt and the workbook's font caches are cleared.

Here are the members you can use inside the callback:

| Member | Data type | Description |
| ------ | --------- | ----------- |
| `FontDirectories` | `IList<string>` | Additional directories to search for font files, beyond the system font directories. |
| `SearchSystemDirectories` | `bool` | Whether the operating system's standard font directories are searched. Defaults to `true`. Set to `false` to restrict resolution to `FontDirectories`. |
| `FontFallbacks` | `IDictionary<string, string[]>` | User-defined font-name fallback chains. Maps a font name to an ordered list of fonts to try when the primary is unavailable. See [Fallback chains](#fallback-chains). |
| `SetScriptFallback(...)` | method | Replaces the per-script glyph fallback chain for a given Unicode script. See [Per-script fallback](#per-script-fallback). |
| `FontResolver` | `IFontResolver` | Replaces the font resolver entirely. For advanced scenarios — see [Advanced: custom font resolution](#advanced-custom-font-resolution). |

### Fallback chains

A fallback chain tells EPPlus which fonts to try when a requested font isn't available. Add an entry to `FontFallbacks`, mapping the primary font name to an ordered list of alternatives:

```csharp
package.Workbook.ConfigureFonts(cfg =>
{
    // If "Corporate Sans" is not available, try these in order.
    cfg.FontFallbacks["Corporate Sans"] = new[] { "Arial", "Open Sans" };
});
```

User-defined chains are tried before EPPlus's built-in fallback chains. If none of the fonts in the chain can be found, resolution continues with the built-in chains and, ultimately, the embedded Archivo Narrow font.

### Per-script fallback

Font-level fallbacks kick in when an entire font is missing. But sometimes a font *is* available and is used for most of the text, yet lacks glyphs for a particular writing system — for example a Latin font that has no Japanese characters. Per-script fallback handles this at the **glyph level**: when the primary font lacks a glyph for a character that belongs to a given script, EPPlus walks the script's fallback chain and uses the first font that contains the glyph.

Configure a script's chain with `SetScriptFallback`:

```csharp
package.Workbook.ConfigureFonts(cfg =>
{
    cfg.FontDirectories.Add(@"C:\MyFonts");

    // Use "Noto Sans JP" for Han (Chinese/Japanese/Korean ideographs)
    // when the primary font lacks those glyphs.
    cfg.SetScriptFallback(UnicodeScript.Han, "Noto Sans JP");
});
```

A few things to keep in mind:

* Setting a chain **fully replaces** the built-in default for that script — there is no merge. You become responsible for providing a complete chain for that script.
* Pass **no font names** (an empty chain) to disable fallback for a script entirely: `cfg.SetScriptFallback(UnicodeScript.Han);`
* **Emoji and Math are always served** by the bundled Noto Emoji and Noto Math fonts, regardless of this configuration.

The `UnicodeScript` enum covers the scripts that are realistic in Office documents, including `Latin`, `Cyrillic`, `Greek`, `Arabic`, `Hebrew`, `Thai`, `Devanagari`, `Han`, `Hiragana`, `Katakana` and `Hangul`.

### Embedding restrictions

When EPPlus embeds a font in a PDF it subsets the font by default — only the glyphs actually used are included, which keeps the file small. Fonts declare, through their OS/2 `fsType` field, whether and how they may be embedded. EPPlus honours those declarations:

* **Installable, Preview & Print, or Editable** embedding — the font is subsetted and embedded normally.
* **No subsetting** — the font may be embedded, but not as a subset. EPPlus embeds the complete, unmodified font instead. This produces a larger PDF but respects the font's terms.
* **Restricted License** — the font declares that it must not be embedded at all. By default EPPlus throws an exception rather than silently embedding a font you may not have the right to embed.

The `fsType` field is the font vendor's *declaration*; it is not a technical lock. If you hold a licence from the font's owner that permits embedding — regardless of what `fsType` says — you can override EPPlus's default handling with `OnFontEmbedding`:

```csharp
package.Workbook.ConfigureFonts(cfg =>
{
    cfg.OnFontEmbedding(info =>
    {
        // You have licensed "Acme Display" for embedding.
        if (info.FontName == "Acme Display")
            return FontEmbeddingDecision.Subset;
        // Everything else follows EPPlus's default handling.
        return FontEmbeddingDecision.Default;
    });
});
```

The callback is invoked once per font about to be embedded and receives a `FontEmbeddingInfo` describing the font: its `FontName` and the `Restriction` it declares (a `FontEmbeddingRestriction` of `None`, `NoSubsetting`, or `NoEmbedding`). You can inspect the declared restriction and decide accordingly — for example, keeping restricted fonts out of the PDF entirely rather than failing the export:

```csharp
package.Workbook.ConfigureFonts(cfg =>
{
    cfg.OnFontEmbedding(info =>
    {
        // We hold no licence for restricted fonts, so keep them out of the PDF
        // and let the fallback chain render their text instead.
        if (info.Restriction == FontEmbeddingRestriction.NoEmbedding)
            return FontEmbeddingDecision.Skip;
        // Everything else follows EPPlus's default handling.
        return FontEmbeddingDecision.Default;
    });
});
```

Return one of:

| Decision | Effect |
| -------- | ------ |
| `Default` | Follow EPPlus's standard handling for the font's declared restriction (throw for Restricted License, embed whole for no-subsetting, subset otherwise). |
| `Subset` | Subset and embed the font, regardless of `fsType`. |
| `EmbedWhole` | Embed the complete font without subsetting. |
| `Skip` | Do not embed the font; its text is rendered with the fallback chain instead (ultimately the last-resort font, Archivo Narrow). Lets you keep a font out of the PDF without failing the export. |

> **You are responsible for compliance.** Returning `Subset` or `EmbedWhole` for a font that restricts embedding asserts that you hold the necessary rights. EPPlus cannot verify any licence you may have obtained and does not check on your behalf.
### How fonts are resolved

When EPPlus needs a font for a piece of text, it resolves it in this order:

1. The requested font, if it can be found in the configured directories (and system directories, unless disabled).
2. A user-defined **font fallback chain** for that font name, if one is configured.
3. EPPlus's built-in font fallback chains.
4. For individual characters the resolved font can't cover, the **per-script glyph fallback** for that character's script.
5. As a final guarantee, the embedded **Archivo Narrow** font.

Because there is always a font to fall back on, rendering never fails because a font is missing. If no available font — including the fallbacks above — contains a glyph for a particular character, that character is rendered using the font's missing-glyph symbol (.notdef) rather than causing an error.

### Advanced: custom font resolution

The font pipeline is built around interfaces, so its parts can be replaced when the built-in behaviour isn't enough. Most notably, you can supply your own font resolver — implement `IFontResolver` (`OfficeOpenXml.Interfaces.Fonts`) and assign it to `FontResolver` — to take full responsibility for producing font data, for example to load fonts from a database or an embedded resource instead of the file system.

```csharp
using OfficeOpenXml.Interfaces.Fonts;

package.Workbook.ConfigureFonts(cfg =>
{
    // MyCustomFontResolver implements IFontResolver
    cfg.FontResolver = new MyCustomFontResolver();
});
```

### Which exports use the font pipeline

Font configuration affects the exports that measure and shape text against real font data:

* **HTML/SVG export** — charts and shapes rendered to SVG.
* **PDF export**.

Other operations, such as saving the workbook as an `.xlsx` file, are not affected by this configuration.

### See also

- [Autofit columns and text measurement](https://epplussoftware.com/docs/worksheet-and-ranges/rows-and-columns/autofit-columns/)
