The frontend for PXE-Manager is entirely template-driven and every page can easily be overridden.

The default templates are in the `templates/default` directory. You can create your own `templates/themename` directory to override any templates.

You can specify which theme should be used by setting `$config['templates']['theme']` to the theme name.

Any files that exist within the theme will be used in preference to those from the default theme.