# Reporting problems and making changes

This is the content for our own D&D character app. [README.md](../README.md) says where it came from and what may be done with it.

Please report problems here, not to Aurora Legacy or the Aurora character builder. They don't look after this version.

## Reporting a problem

Open an [issue](https://github.com/XplosiveP3nguin/DnD-Build-Content-Repo/issues) and say:

- the book, and the name of the thing that's wrong
- what the app shows
- what the book says, with its page number if you can

Don't paste whole pages of a book, and don't attach scans or PDFs. A sentence in your own words is enough.

## Making a change

- Keep a change to one book or one problem, and say in the commit what it puts right.
- Write names, sources and ids the way the files around them do. A book's name must match its `Source` element letter for letter, or the app can't tell which book the element is from.
- Ids use capital letters, numbers and underscores only. Never change the id of something that's already there: characters are saved with it.
- Indent with tabs.

### Links

Every `<file url="...">` in an `<update>` or `<files>` block points to this repository:

```text
https://raw.githubusercontent.com/XplosiveP3nguin/DnD-Build-Content-Repo/master/
```

The file's name must match the end of its link, and the file must be here.

### Versions

When you change a file that has an `<update version="...">`, raise that version, from 0.1.2 to 0.1.3 for example. Once for each set of changes is enough. The books we added ourselves have no version and don't need one.

### Checking it

Commit the change, then run this from the top folder. It needs Python and nothing else:

```sh
python .github/scripts/validate_elements.py --base-ref origin/master
```

It checks the links and versions of the files you changed. [Its own guide](scripts/README.md) says more. It doesn't check the rules themselves, so also open the folder in the app, make a character that uses what you changed, and look at the sheet.
