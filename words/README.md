# DrawNigh word files (1.1.11, Decision 491)

- h/N.json — Strong's Hebrew, numbers N*200 to N*200+199. From the Open Scriptures Hebrew Bible Project's HebrewLexicon (HebrewStrong.xml), CC BY 4.0. The Strong's text itself (1890) is in the public domain.
- g/N.json — Strong's Greek, the same way. From morphgnt/strongs-dictionary-xml, CC0.
- old.json — old English words with plain meanings, written for DrawNigh.
- k/B/C.json — each KJV word of a chapter matched to its Strong's numbers, from eBible's eng-kjv2006 USFM (public domain; copy and script in data/). One list per verse, one string per word of bible.json's text (split on spaces), "" where no number. 99.8% of words matched exactly; 4 verses have none (Mark 9:43, Luke 6:41, Luke 17:36, Rev 12:18, where the verse numbering differs).
- e/X.json — Easton's Bible Dictionary (1897), public domain: {lowercase headword: text}, one-word headwords only, each cut to about 1,000 characters at a sentence end. From the plain-text Easton's.jsonl (Hugging Face JWBickel/BibleDictionaries, via github.com/garydavenport73/eastons-bible-dictionary-json); copy and script in data/.
- t/h/N.json and t/g/N.json — short word meanings (decision 511): {number: [main meaning, other meanings...]}, 200 numbers a file. From the Gloss column of STEPBible's TBESH and TBESG, STEPBible.org based on work at Tyndale House, Cambridge, CC BY 4.0, https://STEPBible.github.io/STEPBible-Data. We shortened and rearranged the data: grouped by Strong's number, names and parts of names left out, "word: sense" split. The longer Meaning column is NOT used (the Hebrew one needs Online Bible's permission). Script in data/tyndale_t.py. Their original files are not copied here.

Each entry: w = the original word, x = how it is written in English letters, p = how to say it, l = Hebrew, Aramaic or Greek, d = meaning, u = how the KJV translates it, s = where the word comes from.
