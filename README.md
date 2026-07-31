# tsLitMan
this shit literature and manga or (this shit Lit Man) sum tuff like dat. ts is a program for me nathan, and any of our other friends who maybe read to see how far we are into something or the lists that we think are tuff.

## running it

`index.html` is the whole thing. No install, no build, no server — open it in a
browser, or turn on GitHub Pages and it works on your phone.

## what it does

A swap is two people reading each other's pick. The card up top draws both
series to scale: a manga as one spine per volume, a trilogy as one block per
book sized to its real page count. Both are measured as percent of their own
series, which is the only way a volume count and a page count can race each
other. A red ribbon marks where each person's bookmark is.

- Type an exact position — the volume, book, and page readouts are fields, so
  you can put in page 213. The buttons are there for quick entry.
- Each person has a shelf: add a book, remove one, rate it out of five, flip it
  between reading and finished.
- **New swap** starts the next trade. Give it a title and either a volume count
  or per-book page counts (`Red Rising 382, Golden Son 442, Morning Star 518`).
  Whatever you were reading stays on your shelf with the rating it earned, so
  the shelf ends up being the record of every swap.

Progress is saved in that browser only — nothing is sent anywhere. **Export**
writes a JSON file and **Import** reads one back, so you can move your shelf to
another phone or hand it to someone else.
