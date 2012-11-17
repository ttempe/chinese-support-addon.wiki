## Anki 1 Compatibility

### Is this plugin compatible with Anki 1 Pinyin Toolkit cards?

Yes it is.
Just make sure the name of the deck is "Chinese".
If you want to use a different deck name, go to Tools->Add-ons->Chinese support->Edit behavior, and modify the anki1_model_name list at the top of the file.

You can find the correct model name by opening the "Add Note" window, clicking the "Type" button at the top, and identifying the type you were using with Anki 1.

### Color gets removed when I edit cards from my Anki1 decks

Please follow these simple steps:

1. Click "Add",
2. Click "Cards",
3. In the "Styling" window (middle left), copy the following :
```css
    .tone1 {color: red;}
    .tone2 {color: orange;}
    .tone3 {color: green;}
    .tone4 {color: blue;}
    .tone5 {color: gray;}
```

Things should get back to normal.

### Colors don't display in the edit window, only on the card view.

That's a known issue.

## Other issues

### Is it possible to change the tone colours, because I use a different colouring system. (Red for first tone is just wrong!)

Yes.

Open the dialog box to add a new card, and click "Cards....".

Now, in the middle left field ("Styling"), scroll down to the bottom. You'll see a list of tone numbers and colors. You can specify a [web color](http://en.wikipedia.org/wiki/Web_color), by name, using one you  find on http://html-color-names.com, including Honeydew and Mediumaquamarine, as a red, green blue hexadecimal triplet (`#d9b7ce`, `#a00`, ...) or with CSS3 functions like `hsl(...)`.

### Automatic pinyin generation seems to be on overdrive and generates about 3 options for each character.


That's because you entered a character with multiple pronunciations (a 多音字).

In the past, you could be learning the wrong pronunciation without knowing. Today, Chinese Support Add-on just adds them all, as a form of warning.

You could just blindly choose the first one, to fall back to the old behavior. Or you can check a dictionary.

In the near future, the add-on will lookup an installed dictionary automatically, saving you the effort, and will display multiple pronunciations only when it's hard to guess or if you didn't install a dictionary.

### I used another model, and now I want to add synonyms.

There currently is no simple way to change the model of an existing card.
It is, however, possible to transform a model to make it support synonyms, by adding all the necessary fields and templates by hand.

### I'm running Linux and I get a SQLAlchemy version warning


    /DATA/thomas/Anki/addons/chinese/cjklib/util.py:51: 
    UserWarning: Module sqlalchemy was already imported from
    /DATA/thomas/Anki/addons/chinese/sqlalchemy/__init__.pyc, 
    but /usr/lib/python2.7/dist-packages is being added to sys.path
    from pkg_resources import (Requirement, resource_filena

That's because the version of SQLAlchemy that's installed on your computer is too recent for the copy of CJKlib that ships with this plugin.

It will still work. However, if the message annoys you, try removing package python-sqlalchemy. Anki1 required it, but not Anki2.

### The sound recording doesn't match my Hanzi!

That's a known issue. Because Google TTS gives the pronunciation based on a given Hanzi, not transcription, it can sometimes use a different transcription from your Anki note.

In this case, you may want to remove the recording altogether, or record your own.

### What's the difference between the two models?

* **Chinese (Compatibility)** is the best model if you are used to Anki 1, or want to use long phrases or short text
* **Chinese Ruby (+synonyms)** is better suited for learning single words. It lets you put multiple Chinese words or alternate spellings on a single note (in the Hanzi2... Hanzi4 fields), which is handy when learning Chinese.

Both work the same way : you type some chinese phrase or sentence in the first field, and extra information (translation, transcription, pronunciation...) are added automatically to the note. You can then update them to your liking.

It is OK to mix both models. However, you can't convert a note to a different model after it has been created.

For beginners, any model will work.
