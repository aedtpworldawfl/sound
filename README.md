# sound
AWFLIONARY is a free audio base: a Wikipedia and Wiktionary, but only for audio. Anyone can create an entry without an account. Every entry is one short audio in Opus format, with a title, a description, aliases and one category.[1] It is made by AEDTP WORLD.
# AWFLIONARY

| Field | Value |
| --- | --- |
| title | AWFLIONARY |
| image | ![](https://aedtpworld.com/awflionary/logo/awflionary.png) |
| caption | AWFLIONARY logo |
| Type | Audio wiki / audio dictionary |
| Made by | [AEDTP WORLD](https://aedtpworld.com) |
| Website | [awflionary](https://aedtpworld.com/awflionary) |
| Entry types | Sound and Pronunciation |
| Audio format | Opus, 32 kbps, WebM |
| IDs | A-Numbers (audios), C-Numbers (categories) |
| Storage | Flat JSON files and GitHub repos |
| Account needed | No |
| API | [api.php](https://aedtpworld.com/awflionary/api.php) |



**AWFLIONARY** is a free audio base: a Wikipedia and Wiktionary, but only for audio. Anyone can create an entry without an account. Every entry is one short audio in Opus format, with a title, a description, aliases and one category.[^1] It is made by AEDTP WORLD.

## What is AWFLIONARY

AWFLIONARY collects *sounds* (what something sounds like) and *pronunciations* (how a word is said). Each entry has its own page, its own audio link and its own JSON link, so people, websites and apps can all use it.

## Two types



**Sound and Pronunciation**

| Type | What it is | Examples |
| --- | --- | --- |
| **Sound** | What something sounds like | Lion Roar, Ocean Waves, Rain |
| **Pronunciation** | How a word is pronounced | Akwaaba (Twi), Bonjour (French), long or hard words |



## How to create an entry

No account is needed.

1. Click **Create** in the top menu.
2. Choose **Create Sound** or **Create Pronunciation**.
3. **Record** with a microphone, **upload** a file, or **paste an audio link**. Upload is optional. An audio link is always allowed.
4. The browser converts the audio to Opus 32 kbps.
5. Add a title (60 characters at most), a description (100 at most) and aliases (20 characters each, up to 5).
6. Pick **one** category. For a Pronunciation, also pick the language.
7. Click **Publish**.

## Audio rules



| Rule | Sound | Pronunciation |
| --- | --- | --- |
| Length | 1 s to 5 s | 1 s to 10 s |
| Codec | Opus, 32 kbps, WebM |  |
| Silence | Allowed | Not allowed |



A Pronunciation is trimmed at the start and at the end where the sound is below -45 dB. Silence in the middle is never trimmed. The audio is then normalized.[^1]

## Audio player

Every audio uses the same music-player style player:

* Play and Stop
* A progress bar
* A time display, *00:00 — 00:00*
* Speed buttons: 0.5x, 1x and 1.5x
* A Repeat loop button

## Categories and IDs

Audios have **A-Numbers** (A1, A2, A3 ...). Categories have **C-Numbers** (C1, C2 ...). The file <code>group.json</code> links each A-Number to one C-Number. IDs are forever: they are never deleted and never reused.

The first categories are Plant, Number, Word, Human, Water, Animal, Place, Object, Instrument and Nature. Users can only pick a category. Only the admin can add one.



**Initial categories**

| ID | Category |
| --- | --- |
| C1 | Plant |
| C2 | Number |
| C3 | Word |
| C4 | Human |
| C5 | Water |
| C6 | Animal |
| C7 | Place |
| C8 | Object |
| C9 | Instrument |
| C10 | Nature |



## Three faces of every audio

Every audio can be opened in three ways. All three are virtual: the logic is inside <code>index.php</code> and there are no real files at these addresses.[^1]



| Face | Forever Link | Pretty Link |
| --- | --- | --- |
| **Database Page** | &lt;code&gt;awflionary/A3&lt;/code&gt; | &lt;code&gt;awflionary/Lion_Roar&lt;/code&gt; |
| **Virtual Audio File** | &lt;code&gt;awflionary/A3.opus&lt;/code&gt; | &lt;code&gt;awflionary/Lion_Roar.opus&lt;/code&gt; |
| **Virtual JSON** | &lt;code&gt;awflionary/A3.json&lt;/code&gt; | &lt;code&gt;awflionary/Lion_Roar.json&lt;/code&gt; |



The **Forever Link** never changes. The **Pretty Link** follows the title, with underscores for spaces. The canonical address of a page is always the Forever Link.

## Wiki data files

All data is kept in the <code>wiki/</code> folder as flat JSON files. One file holds all audios, keyed by A-Number. There is no database.



**Data files**

| File | Holds |
| --- | --- |
| &lt;code&gt;id.txt&lt;/code&gt; | Every A-Number ever created |
| &lt;code&gt;name.json&lt;/code&gt; | Title |
| &lt;code&gt;alias.json&lt;/code&gt; | Aliases (up to 5) |
| &lt;code&gt;description.json&lt;/code&gt; | Description |
| &lt;code&gt;sound.json&lt;/code&gt; | Audio link of Sounds |
| &lt;code&gt;pronunciation.json&lt;/code&gt; | Audio link of Pronunciations |
| &lt;code&gt;audio.json&lt;/code&gt; | Type of each audio |
| &lt;code&gt;categories.json&lt;/code&gt; | All categories |
| &lt;code&gt;group.json&lt;/code&gt; | A-Number to C-Number |
| &lt;code&gt;reference.json&lt;/code&gt; | Source links |
| &lt;code&gt;settings.json&lt;/code&gt; | Upload switch, site name, languages |
| &lt;code&gt;views.json&lt;/code&gt; | Listens |
| &lt;code&gt;protected.json&lt;/code&gt; | Protected IDs |
| &lt;code&gt;history.json&lt;/code&gt; | Every change |
| &lt;code&gt;language.json&lt;/code&gt; | Language of Pronunciations |
| &lt;code&gt;images.json&lt;/code&gt; | Optional image |
| &lt;code&gt;dashboard/reports.json&lt;/code&gt; | User reports (kept outside &lt;code&gt;wiki/&lt;/code&gt;) |



Example of <code>group.json</code>:


```
{ "A1": "C6", "A2": "C3" }
```


## Storage

Audio files are stored in GitHub repositories chosen in <code>config.php</code>. The sound repository and the pronunciation repository are separate. One slot is active for new uploads, and reads check all slots.


```
https://raw.githubusercontent.com/{ORG}/{REPO}/{BRANCH}/{FileName}.opus
```


## API for developers

The API is JSON only, public, read-only and needs no login.[^2]



| Endpoint | Returns |
| --- | --- |
| &lt;code&gt;api.php?id=A1&lt;/code&gt; | One audio |
| &lt;code&gt;api.php?type=sound&lt;/code&gt; | Only Sounds (or &lt;code&gt;pronunciation&lt;/code&gt;) |
| &lt;code&gt;api.php?category=C6&lt;/code&gt; | One category |
| &lt;code&gt;api.php?language=twi&lt;/code&gt; | One language |
| &lt;code&gt;api.php?search=lion&lt;/code&gt; | Search by name, description and alias |
| &lt;code&gt;api.php?list=all&lt;/code&gt; | Every audio |
| &lt;code&gt;api.php?list=categories&lt;/code&gt; | All categories with counts |
| &lt;code&gt;api.php?list=recent&limit=20&lt;/code&gt; | Newest audios |
| &lt;code&gt;api.php?list=trending&limit=10&lt;/code&gt; | Most listened |



An audio object:


```
{
  "id": "A1",
  "name": "Lion Roar",
  "alias": ["Roar", "Big Cat Roar"],
  "description": "The deep roar of an adult male lion",
  "audio": { "sound": "https://raw.githubusercontent.com/aedtpworldawfl/sound/main/Lion_Roar.opus", "pronunciation": null },
  "reference": ["https://example.com/original-lion-roar.mp3"],
  "category": { "id": "C6", "name": "Animal" },
  "type": "sound",
  "language": "universal",
  "views": "637",
  "protected": true,
  "page_url": "https://aedtpworld.com/awflionary/A1",
  "page_url_pretty": "https://aedtpworld.com/awflionary/Lion_Roar",
  "virtual_audio_url": "https://aedtpworld.com/awflionary/A1.opus",
  "virtual_audio_url_pretty": "https://aedtpworld.com/awflionary/Lion_Roar.opus",
  "virtual_json_url": "https://aedtpworld.com/awflionary/A1.json",
  "virtual_json_url_pretty": "https://aedtpworld.com/awflionary/Lion_Roar.json"
}
```


The virtual JSON link returns the same object.

## Download

* **Audio pages:** download the audio as mp3, ogg, m4a, wav, aac or opus. Opus is always available. The other formats need FFmpeg on the server.
* **Database pages:** download the page as html, txt, pdf, md or mediawiki.
* Print and PDF buttons are on the pages.

## More features

* **Embed:** an iframe player that uses the Forever Link.
* **QR code:** made in the browser for the Forever Link.
* **Related:** audios from the same category.
* **Trending:** the top 10 by listens.
* **Report:** sends a report to the admin dashboard.
* **Browser Collection:** saved only in the visitor's browser. There are no likes and no comments.
* **Random:** the Random button opens a random page.

## Views, protection, history and delete

* **Views** count listens, one for each Play.
* **Protected** IDs can only be edited by the admin.
* **History** keeps every change. The admin can restore an earlier version.
* **Delete** is admin only. The ID stays forever and the page shows *This Page Doesn't Have Any Data Yet!*

## Sitemap, feed and SEO

The sitemap lists all six addresses of every audio (page, audio and JSON, each by ID and by name). Empty IDs are skipped. A feed lists the latest audios.[^3]



| Part | Database page | Audio page |
| --- | --- | --- |
| Title | &lt;code&gt;{name} ({id}) - AWFLIONARY&lt;/code&gt; | &lt;code&gt;Listen to {name} ({id}) - Play AWFLIONARY Multilingual Sound: {name}&lt;/code&gt; |
| Canonical | Forever Link (&lt;code&gt;{id}&lt;/code&gt;) | &lt;code&gt;{id}.opus&lt;/code&gt; |
| Structured data | AudioObject, MediaObject, DigitalDocument | AudioObject |



The JSON address sends canonical and alternate *Link* headers instead of HTML meta tags.

## See also

* [AWFLWIKIWORLD](https://aedtpworld.com/wikiworld/index.php/AWFLWIKIWORLD)
* [How To Use AWFLWIKITEXT](https://aedtpworld.com/wikiworld/index.php/How_To_Use_AWFLWIKITEXT)

## References


[Category:Technology](https://aedtpworld.com/wikiworld/index.php/Category%3ATechnology)

[^1]: [AWFLIONARY About page (full documentation)](https://aedtpworld.com/awflionary/about.html).
[^2]: [AWFLIONARY API](https://aedtpworld.com/awflionary/api.php).
[^3]: [AWFLIONARY sitemap](https://aedtpworld.com/awflionary/sitemap.xml).
