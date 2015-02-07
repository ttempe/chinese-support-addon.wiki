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


## Notes and models

### "Chinese (basic)", "Chinese (advanced)": Which one should I use?

You can start with Basic until you're familiar with Anki customization.
You can transform a Basic type into an Advanced one, and back: just follow the [Anki manual](http://ankisrs.net/docs/manual.html#customizing-fields).

### What's the difference between "Chinese (basic)" and "Chinese (advanced)"?

"Chinese (basic)" only has recall (meaning->Hanzi) cards; while "Chinese (advanced)" has both recall and recognition (Hanzi->meaning) cards.

"Chinese (advanced)" also has some extra fields. If you start from a "Chinese (basic)" note type and add the fields by hand, they will be recognized automatically.
* Mean Word (If you don't have that field, the mean word will be added to the Meaning field).
* Also Written (If you don't have that field, the alternate writings will be added to the Meaning field).
* Simplified/Traditional
* Ruby: like the Color field, but with reading annotated on top of each character.
* Silhouette: will convert “一大胡同” into “_ _ _ _”, to be displayed on the front side of recall cards.

### Is it possible to change the tone colours?

Yes. Open the dialog box to add a new card, and click "Cards....".

In "Styling", scroll down to the bottom. You'll see a list of tone numbers and colors. You can specify [any color](http://en.wikipedia.org/wiki/Web_color).

### Can I have cards for listening comprehension?

You can add one yourself easily (this is one of Anki's more powerful features). 
Here's to make a "Listening" model:
1) Click on Add
2) Select your "Chinese (Compatible)" note type, and click on "Cards"
3) Click on "+" in the upper right corner
4) Replace the contents of the "Front Template" with "{{sound}}Listen!"
5) Click "More->Rename", and rename "Card3" to "Listening"

## Issues

### The sound from Google TTS doesn't match my Pinyin!

That's a known issue. Because Google TTS gives the pronunciation based on a given Hanzi, not transcription, it can sometimes use a different transcription from your Anki note.

In this case, you may want to remove the recording altogether, or record your own.

### I didn't find an answer to my question

Please ask it [here](https://anki.tenderapp.com/discussions/add-ons/1646-chinese-support-add-on)!
