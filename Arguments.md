This page explains argument that can be used while loading the `kappak` package.

# Simple arguments

The name are built on the following simple rule : `+something` adds something, `-something` removes (or doesn't add) something, and `something` changes the behavior of something.

* `+beamer` : Adapts `kappak` commands name to `beamer`. This argument will be removed soon, do not use...
* `+compatibility` : Uses the compatibility module.
* `+maths` : Defines maths-related commands. This argument is equivalent to all the `+math.*` arguments combined.
* `+maths.arrows` : Mathematical arrows. This argument will be removed soon, use `+maths` instead.
* `+maths.categories` : Commands for category theory. This argument will be removed soon, use `+maths` instead.
* `+maths.characterAccents` : Accents for letters and greek letters. This argument will be removed soon, use `+maths` instead.
* `+maths.characterStyles` : Styles for letters. This argument will be removed soon, use `+maths` instead.
* `+maths.misc` : Miscalenous commands that are maths-related. This argument will be removed soon, use `+maths` instead.
* `+maths.operators` : Mathematical operators. This argument will be removed soon, use `+maths` instead.
* `maths.scriptCategories` : Uses the script style for categories.
* `maths.swapNumbers` : Makes numbers be displayed before the theorem name, rather than after.
* `+maths.theoremEnvs` : Defines the theorem environments.
* `-maths.theoremStyles` : Make all theorem be displayed using the same font. Usually, remarks are italic whereas definitions are bold.
* `+misc` : Miscalenous commands.
* `+tikz` : Declares the `tikz` commands.

# Keyval arguments

For each key, the default value is the first specified.

* `bbStyle` (`normal`, `bbold`) : Changes the `mathbb` command.
* `chapterStyle` (`normal`, `cb`, `rb`) : Changes the chapter style.
* `encoding` (all values supported by the `inputenc`) : Specifies the encoding used.
* `headerFooterStyle` (`normal`, `classic`, `cb`, `empty`) : Specifies the header and the footer style. If other than `normal`, the `fancyhdr` package will be included.
* `fontSet` (`normal`, `alternate`) : Specifies the font set used.
* `langage` (`french`, `english`) : Specifies the langage in which the document is written. 
* `lineSpacing` (any decimal number, `1` by default) : Specifies the line spacing. Redefines the `baselinestretch` command.
* `margins` (`normal`, `reduced`, `minimal`) : Specifies the margins size.
* `scriptStyle` (`normal`, `euler`, `rsfs`) : Specifies which package (none, `eulerscript`, or `mathrsfs`) is to be used for the mathematical script style.
* `titlePageStyle` (`normal`, `classic`, `bar`, `gm`, `gb`) : Specifies the title page model.
* `version` (`0406`) : Specifies the kappak version to be used.

# Kappak version

The first version of Kappak to introduce versioning is `0406`. There is alias to specifies versions :
* `alpha` : `0407`
* `bellatrix` : `0409`
* `cortana`: `0410`