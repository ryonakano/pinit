# Documentation
We use documentation comments for clarifying interfaces (so-called "Black Box").

Generated documentations are available on [GitHub Pages](https://ryonakano.github.io/pinit/), which is updated per release of the app.
You can also generate documentation locally with the mentioned steps below.

You can refer to them to help your coding and you should edit them if you change the internal behavior
or the interface of methods.

## Generate Documentation From Source Code
Building the source code with the option `doc` to `true` will generate HTML documentation.

You'll need the following extra dependencies to generate documentation:

* valadoc

Assuming that you've already built the project as written in the [README](../README.md#from-source-code-native):

```bash
meson configure builddir -Ddoc=true
meson compile -C builddir
xdg-open builddir/valadoc/index.html
```

## Edit Documentation Comments
You should edit documentation comments if you:

- change the internal behavior of existing methods.
- change the interface (parameters, the return value, etc.) of existing methods.
- add new methods, classes, structs, etc.

You should clarify the behavior, parameters, and the return value in case of methods. Here is an example:

```vala
/**
 * Returns true if this and other contains the same values.
 *
 * @param other Another DesktopFile.
 * @return true if this and other contains the same values.
 */
public bool equals (DesktopFile other) {
```

Refer to [Valadoc](https://valadoc.org/markup.htm) for available markups.
