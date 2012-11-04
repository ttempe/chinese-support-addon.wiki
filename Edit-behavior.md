### About this feature

Learning Chinese is a long and personalized process, and there is no single way to do it right.
In order to help learners make the best of Chinese Pinyin Add-on, you can customize the way notes are entered.

For example, the default behavior is to have a single transcription field. In order to compare multiple transcriptions, you may have created a "Bopomofo" field on your notes model. You can now ask Chinese Support Add-on to automatically fill it up as you input new cards. (Please note that you will also need to modify the card models for new fields to be displayed). 

Note: this is and advanced customization feature not needed for most users. Even thought great care has been taken to make it as straightforward and failsafe as possible, it is recommended that you have some prior programming experience before using it.

In case you get stuck, you can safely delete file addons/chinese/edit_behavior.py from your Anki directory, and a default version of this file will be re-created the next time you run Anki. Therefore, it is a wise idea to make backups of your working customizations.

### How to modify the Edit Behavior

You can access the file directly from the Tools->Add-ons->Chinese support->Editor behavior.

Function update_fields is called each time you leave an input field in the note editor window. It can then be used to update other fields. Note that if you update a non-existent field, it will simply be ignored.

The following functions are provided for your convenience. If they are not sufficient, you can also write your own. Check out the "addons/chinese/edit_functions.py" file in your Anki directory to see all available functions.

