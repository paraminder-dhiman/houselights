# Houselights

A calm glass theme for Jellyfin 12. Dark slate, one lilac accent, and the same look on every page. It is built to scroll smoothly: only a few single panels have real blur.

![Home with the slideshow and rows of tiles](pictures/home.jpg)

![A film page with the picture first](pictures/film.jpg)

![A library](pictures/library.jpg)

![The video player](pictures/player.jpg)

The films in these pictures are invented. The pictures come from a mockup that uses the theme's own file, not from a real server. The extra icons in the top bar come from plugins and are not part of the theme.

## What it covers

- **Jellyfin 12, Modern layout, Dark theme.** Written against the source of Jellyfin's web client 12.4.
- **Desktop and phone sizes.** The TV layout and the Legacy layouts are not covered.
- **Apps:** only those that show Jellyfin's web client can load custom CSS.
- **The admin dashboard** keeps Jellyfin's own look, because Jellyfin doesn't load custom CSS there.
- **The login page** takes the theme only when it is installed for the whole server.

**What was tested:** one server with Jellyfin 12, with the theme installed for the whole server, in a Chromium browser on a Windows PC and on Android phones. Firefox, Safari and iPhones have not been tried yet. You need a browser from 2024 or later. If something looks off, open an issue with a screenshot, your Jellyfin version and your browser.

## Install

Both ways use the same two lines. Leave the second one out if you don't use the slideshow plugin described below.

```css
@import url("https://cdn.jsdelivr.net/gh/paraminder-dhiman/houselights@v1.3.0/houselights.css");
@import url("https://cdn.jsdelivr.net/gh/paraminder-dhiman/houselights@v1.3.0/houselights-media-bar.css");
```

The lines have to stay at the very top of the box, above any other CSS.

### For the whole server

1. Sign in as an admin and open **Dashboard** · **Branding**.
2. If **Custom CSS code** already has text, copy it to a file first.
3. Paste the lines into **Custom CSS code** and click **Save**.
4. Reload Jellyfin in the browser.

### For your own user only

This changes one browser. Everyone else keeps what they have.

1. Click your user picture · **Settings** · **Display**.
2. Set **Theme** to **Dark**.
3. Tick **Disable server-provided custom CSS code** if your server already has a theme.
4. Paste the lines into **Custom CSS code**, scroll down and click **Save**.
5. Reload the page.

### Without a CDN

Open `houselights.css`, copy everything and paste it into the same box instead of the first line. Do the same with `houselights-media-bar.css` below it if you want the slideshow. The font is inside the file, so nothing loads from other sites.

## The slideshow on home

`houselights-media-bar.css` styles the slideshow of [Media Bar Enhanced](https://github.com/CodeDevMLH/jellyfin-plugin-media-bar-enhanced) by CodeDevMLH. It was written against version 3.13.1.0 of that plugin. It is optional, and it does nothing without the plugin.

## Change it

Put your own values below the import lines. The first block in `houselights.css` lists every setting.

**Another accent colour**

```css
:root {
  --hl-accent: #71c9e3;
  --hl-grad: linear-gradient(135deg, #b5f0ff, #71c9e3);
}
```

`--hl-accent` colours progress, favourites and the tab you are on. `--hl-grad` is the main Play button. The watched tick has its own colour, `--hl-watched`.

**No blur, for slower devices**

```css
:root {
  --hl-blur: none;
  --hl-glass: var(--hl-glass-solid);
}
```

**No shadow under tiles**

```css
:root { --hl-tile: none; }
```

**Episodes in a row**

A season shows its episodes as thumbnails: four in a row on a computer, one on a phone. This number is the least width of one episode, so a bigger one gives fewer and larger pictures:

```css
:root { --hl-episode: clamp(17rem, 30vw, 60rem); }   /* three in a row */
```

**Subtitles and the player controls**

While the controls show, subtitles step up so nothing covers them. In Chrome, Brave and other browsers that draw subtitles themselves, a theme can't see where you placed them, so they all move by the same small step. If you keep subtitles at the top of the picture there, turn that off:

```css
:root { --hl-sub-lift: 0rem; }
```

ASS, PGS and VobSub subtitles keep their own place.

**Slower or faster movement**

Every movement reads its time from the first block. This makes the lights go down more slowly when you press Play:

```css
:root { --hl-t-down: 1000ms; }
```

## Update

Each version has its own number in the import lines. To move to a newer one, change `v1.3.0` in both lines. Nothing changes by itself.

## Remove it

1. Go back to the box you pasted the lines into.
2. Delete them, or put your old text back, and click **Save**.
3. For your own user, untick **Disable server-provided custom CSS code** again.
4. Reload the page.

If a page ever breaks so badly that you can't reach your settings, open `#/mypreferencesdisplay` after `/web/` in the address bar. The dashboard never loads custom CSS, so an admin can always remove it there.

## Credits

- [Jellyfin](https://jellyfin.org) · the media server this dresses up
- [Manrope](https://github.com/googlefonts/manrope) · the font, by The Manrope Project Authors
- [Media Bar Enhanced](https://github.com/CodeDevMLH/jellyfin-plugin-media-bar-enhanced) by CodeDevMLH, which builds on [Media Bar](https://github.com/MakD/Jellyfin-Media-Bar) by MakD and the [plugin](https://github.com/IAmParadox27/jellyfin-plugin-media-bar) by IAmParadox27 · the slideshow. The theme uses their class names and none of their code
- [Jellyfin Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced) by n00bcodr · the theme also fits its streaming panel and its icon for active streams

The CSS was written with Claude, Anthropic's AI model. Inder directed the design and tested it on his own server.

Houselights is not an official Jellyfin project.

## Licence

The theme is under the [MIT licence](LICENSE). The Manrope font inside `houselights.css` keeps its own licence, the [SIL Open Font License 1.1](OFL.txt).

## Support

If Houselights makes your evenings a little nicer, you can [support it on GitHub Sponsors](https://github.com/sponsors/paraminder-dhiman). Thank you!
