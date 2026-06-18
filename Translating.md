All translations are thanks to our community of contributors.

If you'd like to help out translating Saber, head to [Weblate](https://hosted.weblate.org/engage/saber-notes/)!

[![Translation status](https://hosted.weblate.org/widget/saber-notes/multi-auto.svg)](https://hosted.weblate.org/engage/saber-notes/)

<details>
<summary>[DEPRECATED] Want to contribute without Weblate?</summary>

These are the instructions from before we started using Weblate. You'll need a GitHub account to continue.

**Please use Weblate if possible. The following method may be removed soon.**

## Adding missing translations

Check [_missing_translations.yaml](https://github.com/saber-notes/saber/blob/main/lib/i18n/_missing_translations.yaml)
to see if any translations are missing.

To add missing translations:
1. Log in to GitHub.
2. Use [this link](https://github.com/saber-notes/saber/edit/main/lib/i18n/_missing_translations.yaml)
   to edit `_missing_translations.yaml`.
3. Update the file with your translations, e.g. updating German (de)
    ```yaml
    de:
      editor:
        newerFileFormat:
          title: Diese Notiz wurde mit einer neueren Version von Saber bearbeitet
          subtitle: Wenn du diese Notiz bearbeitest, können Daten verloren gehen. Möchtest du die Notiz trotzdem öffnen?
          openAnyway: Trotzdem öffnen
          cancel: Abbruch
    # ignore the other languages...
    ```
4. Click the green button to open a pull request! I'll do the rest

## Adding a new language


1. Look for your locale code [here](https://saimana.com/list-of-country-locale-code/),
   e.g. `hi` for Hindi, `fr` for French, `bn` for Bengali, `ar` for Arabic, etc.
2. Use [this link](https://github.com/saber-notes/saber/new/main/lib/i18n)
   to create a new file in `lib/i18n/` called `XX.i18n.yaml`
   where `XX` is your locale code.
3. Copy the contents of an existing file like
   [`lib/i18n/en.i18n.yaml`](https://github.com/saber-notes/saber/blob/main/lib/i18n/en.i18n.yaml)
   and replace the translations with your own.
   If you don't know the translation for a string, just delete the line.
4. Open a pull request!

## Translating app store descriptions

We have 3 formats for app store descriptions:

1. F-Droid/Play Store:

   i. Open `metadata/en-US/` and copy the
      [`full_description.txt`](https://github.com/saber-notes/saber/blob/main/metadata/en-US/full_description.txt)
      and
      [`short_description.txt`](https://github.com/saber-notes/saber/blob/main/metadata/en-US/short_description.txt)
      files into the `metadata/XX/` folder where `XX` is your locale code.
      Then translate the contents of the files.

   ii. I machine-translate changelogs every release so they may not be perfect.
       If you spot a mistake, please edit the translated changelog in
       `metadata/XX/changelogs/<version-code>.txt` where `XX` is your locale code.

2. Linux .desktop file:

   i. Open
   [`flatpak/com.adilhanney.saber.desktop`](https://github.com/saber-notes/saber/blob/main/flatpak/com.adilhanney.saber.desktop)
   and add a line for the `Comment` key with the following format where `XX` is your locale code:
    ```ini
    Comment[XX]=Your translation
    ```
   If you also need to translate the `Name` key, do the same thing.

3. Flathub (optional):

   i. This may be a bit too technical for some contributors. If that's the case,
       just skip this step and let me know in your PR to copy the translations from the above section.

   ii. In [`flatpak/com.adilhanney.saber.metainfo.xml`](https://github.com/saber-notes/saber/blob/main/flatpak/com.adilhanney.saber.metainfo.xml)
       before the `</description>` closing tag, add a line for your translation
       with the following format where `XX` is your locale code:
    ```html
    <p xml:lang="XX">Your translation</p>
    ```

</details>