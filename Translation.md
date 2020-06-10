# Translation

[Translations](https://github.com/wikipedialibrary/TWLight/blob/master/docs/sysadmin.md#translations) are supported in the platform. Please make sure to correctly comment new or updated strings with guidance for translators - to do so, write a comment to the line preceding the string which starts `# Translators:` in python files or `{% comment %}Translators:` in HTML.

In HTML files, make sure to wrap multiline strings with `{% blocktrans trimmed %}`, not just `{% blocktrans %}`, to avoid whitespace and indentation formatting issues.

Where possible, try to keep code and HTML tags outside of strings (i.e. `<p>{% trans "Text" %}</p>` rather than `{% trans "<p>Text</p>" %}`) to avoid confusion for translators. Don't, however, break up sentences into multiple translation blocks. Translators need to see the entire context of a string to translate it accurately.

# Translatewiki

Translations for the platform's interface elements (i.e. everything that lives in this repository) are handled via [translatewiki.net](https://translatewiki.net/wiki/Translating:Wikipedia_Library_Card_Platform), where volunteer contributors add translations. These are synced twice a week - on Mondays and Thursdays.

Translations for database content such as partner descriptions, tags, and send instructions, are not currently handled by translatewiki. We [plan](https://phabricator.wikimedia.org/T171874) to create translatable pages on Meta for translating this content. For now, new translations can be added in the administrator interface.