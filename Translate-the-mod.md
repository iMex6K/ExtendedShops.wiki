<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Mod-uebersetzen) · [Overview](Home)

<a name="translate"></a>

## Translate the mod

The mod's menu, messages, panels, shop tabs and tiles can be shown in any language. English, German and French are
included. You can add another language or improve one of these. You need no programming, only a text editor or
[Poedit](https://poedit.net) (free).

### Make a translation

1. Open the mod's menu and choose **Settings > Translate the mod yourself**. The mod writes `ExtendedShops.pot`, the file
   with all texts, into `plugins\ExtendedShops\languages\` and opens the folder. If you play in a language the mod
   already has, its `.po` file is there too. Change that file instead and go on with step 4.
2. Open `ExtendedShops.pot` in Poedit, choose **Create new translation** and your language, and save the file in the same
   folder under the short code of the language, for example `es.po`, `pl.po` or `pt_BR.po`. In a text editor, copy the
   file under that name and fill in the lines `msgstr ""`.
3. Set `X-Language-Name` at the top of the file to the language's own name, for example `Español`. The menu shows this
   name. In Poedit it is under **Translation > Properties > Extra headers**.
4. Choose your language in **Settings > Language**. While the menu is open, every save of the file appears in the game
   within two seconds. The names in the shops change at the next game start.

You do not have to translate everything. Texts without a translation stay English.

### What to watch for

- **Names in braces** such as `{count}` or `{name}` are filled in by the mod. Do not change them. You can move them within
  the sentence. If the braces differ from the English text, the text stays English.
- **Length:** keep the text about as long as the English one. Longer text gets smaller, wraps or ends in "…".
- **Special characters:** keep `\n` (line break), `\"` and `\\`.
- **Buttons, files and ini keys** such as `LB`, `R3` or `ExtendedShops.ini` stay as they are.

### Send in your translation

Your translation can become part of the mod, so that all players can choose it.

- **With a pull request:** put the file into the folder `languages/` and open a pull request to the branch `dev`.
- **Without a pull request:** pack the file into a zip and attach it to a [feature
  request](https://github.com/iMex6K/ExtendedShops/issues/new?template=feature_request.yml).

Send in only your own work. The [licence of contributions](https://github.com/iMex6K/ExtendedShops/blob/main/.github/CONTRIBUTING.md#licence-of-contributions) applies.

### What stays English

The names of the NPC styles and NPC clothing, the logs, the details of the install check, the Setup, the uninstaller and
the converter window cannot be translated. More details are in [Translating](https://github.com/iMex6K/ExtendedShops/blob/main/docs/translating.md).
