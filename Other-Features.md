# ModeLines
Viasfora supports basic Vim-style modelines in the many text file formats:

```C#
// vim: et:sw=8:ts=8
```

You can find more details about this feature in the corresponding [issue](https://github.com/tomasr/viasfora/issues/14).

# Plain Text Completion

Viasfora supports plain-text based auto-completion. Works in plain-text documents based on the existing contents of the document. Also works in regular code files to supplement the language-provided completion services. For example, you can now have completion on C# strings:

![Plain Text Completion](http://viasfora.com/img/wiki/plain-text.png)

Version 1.9 includes additional settings for this feature, as well as support for using Ctrl+K, Ctrl+T to trigger completion. There are also multiple options that control how, and when this feature can be used.

__Note__: This feature is removed in v3.5.

# Other Features
* __Auto-expand collapsible regions__ when opening a file, or disable outlining completely.
* __Bold as Italics:__ Render any classification item configured to use bold fonts using italics instead.

