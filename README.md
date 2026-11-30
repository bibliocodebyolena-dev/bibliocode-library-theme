# BiblioCode Library

WordPress theme for public libraries by **Olena Masovets · [BiblioCode](https://bibliocode.com.ua/)**.

## Status

**0.1.0 compatibility preview is being validated.** Do not deploy to a production website yet.

Initial codebase: modified ColorMag 4.2.11 by ThemeGrill (GPLv3). The first release retains ColorMag's hook, widget-area and Customizer identifiers to preserve the current site design during migration. The LMCBS-specific CSS and custom 404 template are part of the preview build.

The complete theme source will be committed after staging validation; the repository currently tracks project initialization.

## Migration requirements

- Preserve appearance of lmcbs.lutsk.ua on desktop and mobile.
- Keep the `colormag_advertisement_above_the_footer_sidebar` widget area and existing widget assignments.
- Keep header, menu, sidebar and footer layout settings.
- Preserve WordPress post/category templates and 404 layout.
- Never overwrite existing Customizer settings when switching themes.
- Retain GPLv3 attribution for the upstream ColorMag source.

**Author:** Olena Masovets · BiblioCode (https://bibliocode.com.ua/).
