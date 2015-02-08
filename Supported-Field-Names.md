This page describes the different types of fields that the Chinese support addon supports and the names for which they will work. Names are separated by "/".

Knowing which field names are accepted is useful if you want to make your own note types, or if you want to add Pinyin and Bopomofo on the same card.

Accepted field names as well as other settings can be found and edited under Tools->Chinese support->Edit Behavior.

***


 <table style="width:100%">
  <tr>
    <td>Field Type</td>
    <td>Field Names</td>
    <td>Description</td>
    <td>Notes</td>
  </tr>
  <tr>
    <td>Hanzi_fields</td>
    <td>Expression/Hanzi/Chinese/汉字/漢字/中文</td>
    <td>Input the word you want to study here.</td>
    <td>Will only accept Chinese characters (Simplified or Traditional). Will not accept Pinyin. Other fields depend on this field.</td>
  </tr>
  <tr>
    <td>Meaning_fields</td>
    <td>Meaning/Definition/意思/翻译/翻譯/解释/解釋</td>
    <td>Will auto-fill with the meaning of the word pasted in Hanzi_fields.</td>
    <td>Will use the dictionary specified under Tools->Chinese Support->Set Transcription. If no dictionary is specified, this field will not fill.</td>
  </tr>
  <tr>
    <td>English_fields</td>
    <td>English/英语/英語/英文</td>
    <td>Will auto-fill with the meaning of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with English regardless of the dictionary specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>German_fields</td>
    <td>German/Deutsch/德语/德語/德文</td>
    <td>Will auto-fill with the meaning of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with German regardless of the dictionary specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>French_fields</td>
    <td>French/le français/法语/法語/法文</td>
    <td>Will auto-fill with the meaning of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with French regardless of the dictionary specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>Transcription_fields</td>
    <td>Reading</td>
    <td>Will auto-fill with the transcription of the word pasted in Hanzi_fields.</td>
    <td>Will use the method of transcription specified under Tools->Chinese Support->Set Transcription. If the character is a 多音字, then only one pronunciation will be chosen.</td>
  </tr>
  <tr>
    <td>Pinyin_fields</td>
    <td>Pinyin/PY/拼音/大陆拼音/大陸拼音</td>
    <td>Will auto-fill with the transcription of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with Pinyin regardless of the method of transcription specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>PinyinTW_fields</td>
    <td>PinyinTW/PYTW/臺灣拼音/台灣拼音/台湾拼音</td>
    <td>Will auto-fill with the transcription of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with Pinyin (Taiwan) regardless of the method of transcription specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>Cantonese_fields</td>
    <td>Cantonese/廣東話/广东话/粵語/粤语/廣州話/广州话/粵/粤/粵拼/粤拼</td>
    <td>Will auto-fill with the transcription of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with Jyutping regardless of the method of transcription specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>Bopomofo_fields</td>
    <td>注音符號/註音符號/注音符号/Bopomofo/ㄅㄆㄇㄈ</td>
    <td>Will auto-fill with the transcription of the word pasted in Hanzi_fields.</td>
    <td>Will always fill with Bopomofo regardless of the method of transcription specified under Tools->Chinese Support->Use local dictionary.</td>
  </tr>
  <tr>
    <td>Sound_fields</td>
    <td>Audio/Sound/Spoken/声音/聲音</td>
    <td>Will auto-fill with the pronunciation of the word pasted in Hanzi_fields.</td>
    <td>Will use the TTS engine specified under Tools->Chinese Support->Set speech engine. The audio may not match the transcription: see < https://github.com/ttempe/chinese-support-addon/wiki/Frequently-asked-questions >.</td>
  </tr>
  <tr>
    <td>Sound_Mandarin_fields</td>
    <td>Sound - Mandarin</td>
    <td>Will auto-fill with the pronunciation of the word pasted in Hanzi_fields.</td>
    <td>Will always use Google TTS (Mandarin) regardless of the TTS engine specified under Tools->Chinese Support->Set speech engine.</td>
  </tr>
  <tr>
    <td>Sound_Cantonese_fields</td>
    <td>Sound - Cantonese</td>
    <td>Will auto-fill with the pronunciation of the word pasted in Hanzi_fields.</td>
    <td>Will always use Google TTS (Cantonese) regardless of the TTS engine specified under Tools->Chinese Support->Set speech engine.</td>
  </tr>
  </tr>
  <tr>
    <td>Simplified_fields</td>
    <td>Simplified/Simp/Simp./简体/簡體/简化/簡化/简体字/簡體字/简化字/簡化字</td>
    <td>Will auto-fill with the simplified form of the word pasted in Hanzi_fields.</td>
    <td>If the word pasted in Hanzi_fields is already in simplified form, or if no simplified form can be found, this field will remain blank.</td>
  </tr>
  <tr>
    <td>Traditional_fields</td>
    <td>Traditional/Trad/Trad./繁体/繁體/繁体字/繁體字</td>
    <td>Will auto-fill with the traditional form of the word pasted in Hanzi_fields.</td>
    <td>If the word pasted in Hanzi_fields is already in traditional form, or if no traditional form can be found, this field will remain blank.</td>
  </tr>
</table> 

