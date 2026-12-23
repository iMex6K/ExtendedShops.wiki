<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Mit-Modmee) · [Overview](Home)

<a name="modmee"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-modmee.jpg?v=5" alt="Modmee" width="100%">

**Modmee Character Editor** is not fully supported yet. Modmee applies its own saved look again and again, which can
remove styles you bought in the shops. To prevent this, Modmee has to read the bought styles through the [mod
API](Mod-API) of ExtendedShops. This requires an update of Modmee.

- **Hairstyle previews:** if the barber shows no hairstyle previews while Lucia uses a Modmee character, add the line
  `dress_gate=0` to Modmee's `modmee.ini`. Without this line, Modmee replaces the outfits of the shop's preview
  character.
- **Faces:** ExtendedShops [fits the styles](Features#fitted-to-your-body) to the faces of Modmee characters.
- **[Play as](Features#play-as)** is disabled while Modmee is loaded.
