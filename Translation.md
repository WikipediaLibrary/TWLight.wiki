# Translation

[Translations](https://github.com/wikipedialibrary/TWLight/blob/master/docs/sysadmin.md#translations) are supported in the platform. Please make sure to correctly comment new or updated strings with guidance for translators - to do so, write a comment to the line preceding the string which starts `# Translators:` in python files or `{% comment %}Translators:` in HTML.

The translator comment **must** be placed on the line immediately above the start of the translated string. For example, this will not be picked up by Django:
```
# Translators: This is a translation comment
x = y + 1
variable = _("Translated string")
```

The comment must immediately precede the translatable string:
```
# Translators: This is a translation comment
variable = _("Translated string")
```

Multi-line comments are also permitted:
```
# Translators: This is a translation comment
# This is still a translation comment
variable = _("Translated string")
```

In HTML files, make sure to wrap multiline strings with `{% blocktrans trimmed %}`, not just `{% blocktrans %}`, to avoid whitespace and indentation formatting issues.

Where possible, try to keep code and HTML tags outside of strings (i.e. `<p>{% trans "Text" %}</p>` rather than `{% trans "<p>Text</p>" %}`) to avoid confusion for translators. Don't, however, break up sentences into multiple translation blocks. Translators need to see the entire context of a string to translate it accurately.

String translation will only work if the first line of the string is on the same line as the `ugettext` function. For example, this will not function correctly:
```
_(
"A very long string which "
"requires a newline"
)
```

Instead, the first line must be level with the function call:
```
_("A very long string which "
"requires a newline"
)
```

# TranslateWiki

Translations for the platform are handled via [translatewiki.net](https://translatewiki.net/wiki/Translating:Wikipedia_Library_Card_Platform), where volunteer contributors add translations. These are synced twice a week - on Mondays and Thursdays.

See [Editing resource descriptions](https://github.com/WikipediaLibrary/TWLight/wiki/Editing-resource-descriptions) and [Editing tags](https://github.com/WikipediaLibrary/TWLight/wiki/Editing-tags) for guidance on adding and editing that data.

# Language data

The `locale/language-data.json` file contains all the language codes, autonyms, and script metadata used throughout The Wikipedia Library project. An automated [GitHub Action workflow](https://github.com/WikipediaLibrary/TWLight/actions/workflows/language-data.yml) is configured to create a pull request each month, which contains the latest version of the file from the [upstream repository](https://github.com/wikimedia/language-data).

Django only supports a few languages by default, so TWLight [overrides](https://github.com/WikipediaLibrary/TWLight/blob/master/TWLight/settings/base.py) the default translation settings with additional metadata included in the JSON file.