# Localization guide

pytrainer currently uses [GNU gettext](http://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/) to support different languages.

## How to add new language?

You need to complete 3 steps:

1. Infrastructure
    * Add [locale](http://en.wikipedia.org/wiki/Locale) in `utils/translator.sh` script
    * Create appropiate path: `locale/<new_locale>/LC_MESSAGES/`
    * Create appropiate Makefile for `<new_locale>` 
    * Change `setup.py` script to let it install [new localization file](http://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/MO-Files.html) 

1. Creation of `pytrainer.mo` file through [po file](http://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/PO-Files.html)

    Good idea is to create an empty file:

    `touch locale/<new_locale>/LC_MESSAGES/pytrainer_<new_locale>.po`

    and then execute `utils/translatior.sh` script. It will:

    1. Parse pytrainer and retrieve everything elegible to be translated
    1. Launch gettext catalogs ([.po files](http://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/PO-Files.html)) editor ([poedit](http://www.poedit.net/), [gtranslator](http://projects.gnome.org/gtranslator/)) to make translations (user input needed!)
    1. Merge old localization file and new one created through the editor -> `pytrainer_<new_locale>.po`
    1. Compile po file to obtain `locale/<new_locale>/LC_MESSAGES/pytrainer.mo` 

1. Make pytrainer aware of new localization.

    Executing `setup.py` script gets locale from working copy and copies `pytrainer.mo` to final destination.

At next start of pytrainer `<new_locale>` will be available 