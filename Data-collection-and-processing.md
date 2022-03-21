# Data collection and processing

The goal of this page is to list the data that I think should be collected, the purpose and how to ensure transparence and respect of privacy.

It is of utmost importance to offer the user of the application meaningful choices about how he is going to use it.
So the user will be able to choose which data collection tier he wants to allow. (Options should be individually selectable, though some options would require others)
Below, "local" means the data will stay on the device
* No data collection at all (equivalent to private mode on a web browser)
* Basic local data collection (support basic functionality, eg. search history)
  * Option to automatically wipe entries after X days
* Local database (transcript of text scanned)
  * Note: the profile can be inferred from the database
* Local profile (which words the user knows, which words the user do not know, what's the user overall level in various vocabulary fields)
* Contribute database
  * Entries will be standalone, without metadata linking to a user or other entries. So it should be impossible to rebuild a profile, much less to identify the user. Nonetheless, we should be careful to avoid entries which could contain plain personal informations (such as mail transcript).
* Contribute profile
  * The user should not be identifiable beside a secure profile ID. Nonetheless, this data should be considered sensitive and protected with the best security and privacy standards.

In any case, any data uploaded should be encrypted before sending to the server. The server stores encrypted data and do not know how to decrypt it. The data is then downloaded by the for IA training developer (me), and decrypted on the fly as AI processes it (without saving the unencrypted data to disk).

## Basic local data collection

Mainly, search history, favoriting words, manual lists. Basic data to support basic features one would reasonably expect from a dictionary falls here. With this mode, the data is not subject to local data collection.

## Local database

The purpose of the local database is to serve later as a real-life reference for the user. Whenever the user searches a word, he can find out the sentences, the context in which he encountered this word, which can be more useful than just a definition and a few standard examples.

The local database only stores transcript data, extracted from scans or audio. The transcripts are plainly visible by the user in a chronological history.

The user should be able to pause and resume transcript collection at any time, delete individual entries manually, or delete all entries collected recently (similar to how web browsers allow you to clear today's or this week's history/cookies) in case he was using the app to help him in a private discussion, but forgot to turn off the collection.

When saving a transcript to the local database, we can also try to detect if it looks like a personal mail, and ask the user to explicitely confirm saving or wiping before proceeding.

## Local profile

The local profile will keep a list of words, and how confident the system is that the user knows or do not know the word.

The local profile will then classify the words, giving each of them a score depending on whether they
* correspond to the user level
* are not already known by the user
* are relevant to the user (have already been seen by the user in real-life, or is likely to be seen by the user)
* support important vocabulary (words are related to each other - A simple exemple is seeing summer : it would be useful to learn the other seasons even though they are not relevant right now. It is probably easier to remember all four seasons together rather than just one. Another exemple is words which share the same kanjis using the same pronunciation)

The highest score words are picked for the user to review and learn (review is limited to words that have been seen).

The local profile will also keep timestamps of when the user used the app for review or learning, and how long, as well as when the user indicated that he doesn't know a word. The goal is to be able to infer the learning rythm of the user. At which rate does he learn, at which rate does he forget, in order to give him just the right amount of vocabulary to learn or review based on the time he has, and to better choose when to 

## Contributing database

This will allow the user to upload, manually or automatically, the extracted transcripts that are in the local database. If uploading automatically, it should be done with a minimum of one week delay after collection. This will ensure that the user has a chance to wipe private data, preventinging its upload. When we're about to upload this data, we should notify the user to give a last chance to either postpone, abort or review the data and potentially wipe it.

Contributing the database will allow the AI to better understand which words often comes together, in the same phrase, or in the same text, in which context they are used. This will increase the relevance of words we're picking for the user to learn.

The transcripts should never be used for another purpose than machine learning. It is very important to ensure this, as they may contain copyrighted material (is it actually legal to process it?) or worst : personal conversation/correspondance that slipped by.

## Contributing profile

The profile will be automatically updated once in a while. This will allow to generate data such as "given I know words X Y and Z, how likely is it I know W", which is at the core of the learning experience, to avoid nagging the user reviewing words he already knows.