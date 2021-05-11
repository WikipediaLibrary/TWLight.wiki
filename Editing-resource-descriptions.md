When creating or editing a resource, the short and long descriptions cannot be edited in the administrator interface. Instead, changes need to be submitted via Github.

Changes to these files will take a short amount of time to be picked up by the Library Card platform (usually no more than 30 minutes). The only files which should be edited on Github are the `en` and `qqq` files - all others should be edited via [https://translatewiki.net/wiki/Translating:Wikipedia_Library_Card_Platform](TranslateWiki).

# Creating a resource
To create a new resource:
* Create an entry via the Library Card administrator interface
* Open the English descriptions file ([partner_descriptions.json](https://github.com/WikipediaLibrary/TWLight/blob/master/locale/en/partner_descriptions.json)) and click the 'Edit this file' pencil
  * Add a new line with the following format: `"<NUMBER>_short_description": ",<DESCRIPTION>",` replacing `<NUMBER>` with the new resource's database ID (the one that appears in the URL when you click on the resource) and `<DESCRIPTION>` with the short description. Likewise, optionally add a line `"<NUMBER>_description": ",<DESCRIPTION>",` if a long description is required.
* Open the qqq file ([partner_descriptions.json](https://github.com/WikipediaLibrary/TWLight/blob/master/locale/qqq/partner_descriptions.json)) and click the 'Edit this file' pencil
  * Add a new line with the following format: `"<NUMBER>_short_description": ",<TRANSLATOR COMMENT>",` replacing `<NUMBER>` with the new resource's database ID and `<TRANSLATOR COMMENT>` with a helpful descriptive comment for translators. Likewise, optionally add a line `"<NUMBER>_description": ",<TRANSLATOR COMMENT>",` if a long description was added. The formatting for this can usually copy the other translator comments.

# Editing a resource
To edit an existing resource:
* Find the resource's number in the Library Card
* Navigate to the English partner description ([partner_descriptions.json](https://github.com/WikipediaLibrary/TWLight/blob/master/locale/en/partner_descriptions.json)) and click the 'Edit this file' pencil
* Edit the line corresponding to the resource's database ID