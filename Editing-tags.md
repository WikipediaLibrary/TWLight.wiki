Resource tags must be added and edited via Github, and are then managed per resource in the administrator interface.

Changes to these files will take a short amount of time to be picked up by the Library Card platform (usually no more than 30 minutes). The only files which should be edited on Github are the `en` and `qqq` files - all others should be edited via [https://translatewiki.net/wiki/Translating:Wikipedia_Library_Card_Platform](TranslateWiki).

# Creating a tag
To add a new tag:
* Open the English tags file ([tag_names.json](https://github.com/WikipediaLibrary/TWLight/blob/master/locale/en/tag_names.json)) and click the 'Edit this file' pencil
  * Add a new line among the other entries with the format `    "<NAME>_tag": "<TAG NAME>",` replacing `<NAME>` with the tag's name (replace spaces with dashes) and `<TAG NAME>` with the text which will be displayed to users.
* Open the qqq file ([tag_names.json](https://github.com/WikipediaLibrary/TWLight/blob/master/locale/qqq/tag_names.json)) and click the 'Edit this file' pencil
  * Add a new line among the other entries with the format `    "<NAME>_tag": "<TAG NAME> tag. Partners who have content about <TAG NAME> will have this tag.",` replacing `<NAME>` with the tag's name (replace spaces with dashes) and `<TAG NAME>` with the text which will be displayed to users.

# Editing tags for a resource
To edit the tags associated with a resource:
* Open the library administrator interface and navigate to the resource.
* In the 'New tags' field, update the JSON list of tags

If you receive a message stating that a tag doesn't exist you may need to wait for a newly added tag be deployed to the tool before saving.