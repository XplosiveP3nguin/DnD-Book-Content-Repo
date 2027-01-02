# DnD-Book-Content-Repo

Rules content for our own D&D character app, which downloads it from here. This is an unofficial fan project for **personal use only**. It is **not for commercial use**: nothing here is sold, and nothing here may be used to make money.

## Where the content comes from

The data was originally pulled from **[AuroraLegacy/elements](https://github.com/AuroraLegacy/elements)**, the community project that maintains content files for the Aurora character builder. We used it as our baseline, and its full history is kept in this repository so that its contributors keep their credit. Thank you to everyone who worked on it.

We have built on that baseline since:

- **Checks and corrections.** We have made several passes over the content to check that it is correct and up to date. So far that has included checking that every file loads without errors and correcting book titles and release dates. Checking the rules themselves is still in progress, so mistakes may remain.
- **Newer content.** We have added books that were not in the baseline:
  - Adventures in Faerûn
  - Arcana Unleashed
  - Arcana Unleashed: Deadfall
  - Astarion's Book of Hungers
  - D&D Beyond Drops (May to December 2026)
  - Eberron: Forge of the Artificer
  - Heroes of Faerûn
  - Heroes of the Borderlands
  - Lorwyn: First Light
  - Netheril's Fall
  - Ravenloft: The Horrors Within
  - World of Warcraft
- **Dungeon Master content.** Monster stat blocks, and the rules and tables for running a game, are in a `dm` folder inside each book's folder, or in files ending in `-monsters.xml` under `supplements/misc` and `supplements/dnd-beyond`. This also brought in the monsters of Stranger Things: Welcome to the Hellfire Club.
- **Smaller releases.** Monsters, magic items and rules from Adventure Atlas: The Mortuary, Domains of Delight, Dragon of Icespire Peak, Dungeons & Dragons vs. Rick and Morty, Hunt for the Thessalhydra, Misplaced Monsters: Volume One, Monstrous Compendium Volume Four, Mordenkainen's Fiendish Folio, Thieves' Gallery, Wayfinder's Guide to Eberron, and World of Warcraft: Deadmines and Icecrown Citadel.
- **Playtest options.** We have added Unearthed Arcana from 2025 and 2026, and some options from the 2022–23 playtests that were never published.
- **Other publishers' books.** We have added Exploring Eberron, both editions of Grim Hollow: The Players Guide and Grim Hollow: The Campaign Guide, Grim Hollow: Player Pack, Tal'Dorei Campaign Setting Reborn, Book of Ebon Tides, Tome of Beasts 2 and 3, and Creature Components: Tome of Beasts.

Please report problems with this version here, not to Aurora Legacy.

## Using it

These files are meant for use with books you already own. They are not a replacement for the books, so please buy them and support the people who make them. Only access content in line with your local laws.

## Rights and credits

- Dungeons & Dragons, its settings and its rules text belong to Wizards of the Coast LLC.
- Warcraft and World of Warcraft, with their characters and settings, belong to Blizzard Entertainment, Inc.
- Exploring Eberron belongs to Keith Baker Presents, and the Grim Hollow books to Ghostfire Gaming.
- Tal'Dorei Campaign Setting Reborn belongs to Darrington Press, Book of Ebon Tides and the Tome of Beasts books to Kobold Press, and Creature Components to Playground Adventures.
- The creatures of Tome of Beasts 2 and 3 are Open Game Content, apart from the named ones in Tome of Beasts 3. The licence is in `LICENSE.md` in each book's folder.
- Content from other publishers, and all images, belong to their respective owners.

We claim no ownership of any of this material, and we grant no licence to it. This project is not affiliated with, endorsed by or sponsored by Wizards of the Coast, Blizzard Entertainment, Aurora Builder, Aurora Legacy or any other publisher.

If you own the rights to something here and have a concern, please [open an issue](https://github.com/XplosiveP3nguin/DnD-Book-Content-Repo/issues) and we will look into it promptly.

## How the files are organised

- `core`, `supplements`, `unearthed-arcana` and `collaborations` follow Aurora Legacy's layout.
- The books we added are in `supplements`, one folder each: `adventure-atlas-the-mortuary`, `adventures-in-faerun`, `arcana-unleashed`, `arcana-unleashed-deadfall`, `astarions-book-of-hungers`, `dnd-beyond-drops`, `domains-of-delight`, `dragon-of-icespire-peak`, `eberron-forge-of-the-artificer`, `heroes-of-faerun`, `heroes-of-the-borderlands`, `hunt-for-the-thessalhydra`, `lorwyn-first-light`, `misplaced-monsters-volume-one`, `monstrous-compendium-4`, `mordenkainens-fiendish-folio`, `netherils-fall`, `ravenloft-the-horror-within`, `rick-and-morty-lost-dungeon-of-rickedness`, `thieves-gallery`, `wayfinders-guide-to-eberron`, `welcome-to-the-hellfire-club`, `world-of-warcraft`, `world-of-warcraft-deadmines` and `world-of-warcraft-icecrown-citadel`. They need no index file, because the app downloads every `.xml` file in a book's folder when there is no index beside it.
- The playtest options we added are in `unearthed-arcana`, in the folders whose names start with `2025-` or `2026-`, and in `unpublished-playtest`. The other publishers' books are in `collaborations`. The app leaves both out of a character until you switch them on.
- To bring in later changes from the baseline, merge the `master` branch of `https://github.com/AuroraLegacy/elements.git`. The files' download addresses point to this repository, so point any the merge brings in here too. The check in `.github/scripts` finds the ones that don't. It runs by itself only on a pull request, so run it by hand before pushing a merge.
