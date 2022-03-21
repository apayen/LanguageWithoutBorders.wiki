# Welcome to the LanguageWithoutBorders wiki!
## Project overview

The goal is to create a FOSS mac & iOS application to assist me with learning languages (mainly Japanese and Chinese, but could be extended later).
So I'll build this app based on my own learning experience and workflows. Hopefully, if it works for me, it works for you too. There is no guarantee though.

As a Japanese learner, the thing that works best for me is to learn from real experience rather than textbook. I lookup the vocabulary that I encounter in my daily life, in the games I play, the books I read, the anime I watch, sometime note it down and remember the things that comes a lot in the text.

Looking up words, and writing them down is a lot of manual work that gets into the way and slows me down, so I often skips it. Also, it can be difficult to prioritize which words to remember. Though I tend to remember either words that are not extremely difficult (the kind that don't even show up in a dictionary) because they require a lot of effort to search, ask colleagues about for help... Or the words for which I guess the meaning from context. Last are the words that are very frequent in the material that looking up every time may be a pain, but I may forget them later if they do not come up soon enough.

I can probably be much smarter about which vocabulary I should learn based on my level, interests, things I read, and the news.

## Application workflow

* Simple dictionary, lookup words by entry, pronunciation, translation, definition, or related words
  * Unless looking for a specific entry, matching results should be sorted by relevance and prioritized based on my own level
* Material scanning (audio, image, video, text). The app may be in the background while reading something on my phone.
  * Extract all the text from the material, keep it locally for future reference.
  * Extract all words from the material. When switching to the app, display all the vocabulary the app thinks I don't already know, and color code them based on how difficult they are compared to my level. They are then added to the encountered vocabulary list, along with when and how many times. More on this later.
* Smart review and learning
  * Based on my level, the vocabulary I encountered recently, the fields I'm interested in, the vocabulary that comes up in the news currently, an IA would pick up a limited list of vocabulary I should learn.
  * Review would limit to the vocabulary encountered, whereas learning would expand on new vocabulary not yet encountered but which could be useful for speaking for instance (or will likely come up sooner or later anyway). In Japanese, it is also efficient to learn multiple words with a specific Kanji, as it gives a clearer picture what the Kanji describes, making in turn vocabulary using this Kanji easier to remember. So even if a word is not directly useful in daily life, it may be useful to strengthen the comprehension of other words.
* Smart practice
  * Recommends material (news, and whatnot) appropriate for my level containing the vocabulary I am currently learning.
    * For audio material, I could for instance extract the words used from lyrics to build a database
    * For movies, anime etc... I guess I can download subtitle files from netflix to build the database