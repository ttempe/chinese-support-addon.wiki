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


## Other issues

### Is it possible to change the tone colours, because I use a different colouring system. (Red for first tone is just wrong!)

Yes.

Open the dialog box to add a new card, and click "Cards....".

Now, in the middle left field ("Styling"), scroll down to the bottom. You'll see a list of tone numbers and colors. You can specify a [web color](http://en.wikipedia.org/wiki/Web_color), by name, using one you  find on http://html-color-names.com, including Honeydew and Mediumaquamarine.

### The sound from Google TTS doesn't match my Pinyin!

That's a known issue. Because Google TTS gives the pronunciation based on a given Hanzi, not transcription, it can sometimes use a different transcription from your Anki note.

In this case, you may want to remove the recording altogether, or record your own.

### Can I have cards for listening comprehension?

You can add one yourself easily (this is one of Anki's more powerful features). 
Here's to make a "Listening" model:
1) Click on Add
2) Select your "Chinese (Compatible)" note type, and click on "Cards"
3) Click on "+" in the upper right corner
4) Replace the contents of the "Front Template" with "{{sound}}Listen!"
5) Click "More->Rename", and rename "Card3" to "Listening"
