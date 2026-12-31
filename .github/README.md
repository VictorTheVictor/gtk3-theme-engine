# gtk3-theme-engine

GTK 3.24.52 with theme engines: a module can draw the widgets instead of CSS.

This is a fork of [GTK](https://gitlab.gnome.org/GNOME/gtk), from its release 3.24.52, with one change on
top. GTK's own README is [here](../README.md).

GTK 2 drew its widgets through theme engines. GTK 3 has only CSS themes since 3.14, which cannot draw what a
desktop's own theme files hold. With `GTK3_THEME_ENGINE=/path/to/module.so`, that module supplies the theme's CSS
(sizes, colors, fonts) and is offered each box before GTK draws it. Without that variable, GTK draws as ever.
`GTK_THEME` turns the engine off.

No engine is included here. The branch `theme-engine` is the change, `gtk-3-24` is GTK's own branch.
[gtk3-qt-file-picker](https://github.com/VictorTheVictor/gtk3-qt-file-picker) and
[gtk3-wine-file-picker](https://github.com/VictorTheVictor/gtk3-wine-file-picker) have the same change, together
with other file dialogs.

## Build

```
meson setup build --prefix=/usr --buildtype=release
meson compile -C build
```

To try it without installing it:

```
LD_LIBRARY_PATH=build/gtk:build/gdk GTK3_THEME_ENGINE=$PWD/engine.so PROGRAM
```

`sudo meson install -C build` replaces the system's GTK 3. It is safer to build it as a package of your
distribution, which can be removed again.

## Write an engine

The interface is described in [gtk/gtkthemeengine.h](../gtk/gtkthemeengine.h). GTK does not install that header;
copy it to the engine. With an engine, spin buttons have their arrows one above the other, and the
engine has to draw them. This one draws flat blue buttons and those arrows, and leaves everything else to GTK:

```c
/* gcc -shared -fPIC -o engine.so engine.c $(pkg-config --cflags --libs gtk+-3.0) */
#include <string.h>
#include "gtkthemeengine.h"

int gtk_theme_engine_init (int abi)
{
  return abi == GTK_THEME_ENGINE_ABI;
}

int gtk_theme_engine_draw (cairo_t *cr, const GtkThemePart *part, double x, double y, double width, double height)
{
  if (part->kind != GTK_THEME_PART_BOX || strcmp (part->name, "button") != 0)
    return 0;
  cairo_set_source_rgb (cr, 0.2, 0.4, part->state & GTK_STATE_FLAG_ACTIVE ? 0.6 : 0.9);
  cairo_rectangle (cr, x, y, width, height);
  cairo_fill (cr);
  if (strstr (part->path, "spinbutton"))
    {
      const double middle = x + width / 2, top = y + height / 2, up = strstr (part->path, ".up") ? 1 : -1;

      cairo_set_source_rgb (cr, 1, 1, 1);
      cairo_move_to (cr, middle - 4, top + 2 * up);
      cairo_line_to (cr, middle + 4, top + 2 * up);
      cairo_line_to (cr, middle, top - 2 * up);
      cairo_fill (cr);
    }
  return GTK_THEME_DREW_BOX;
}
```

## License

LGPL-2.1-or-later, as GTK ([COPYING](../COPYING)).
