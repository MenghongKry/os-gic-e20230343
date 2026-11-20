# Lab 3 — Wildcards, Hard Links and Symbolic Links: individual report

- Student name/ID: Kry Menghong / e20230343
- Ubuntu username: gic-kry-menghong
- My values (`oslab values lab3`): name = forest, tag = old, v1 = 125, v2 = 180
- Files: `evidence/wildcards.txt`, `evidence/links.txt`, `evidence/replacement.txt`, `evidence/checkpoint.txt`

## What I Saw

| State | What `cat` printed for the hard link | What `cat` printed for the symbolic link | What `readlink` printed |
|---|---|---|---|
| Before the rename | `version 125` | `version 125` | `forest.txt` |
| After the rename, before the repair | `version 125` | `cat: forest-soft.txt: No such file or directory` | `forest.txt` |
| After a new file took the old name | `version 125` | `version 180` | `forest.txt` |
| After my repair | `version 125` | `version 125` | `forest-old.txt` |

My repair (the two commands I wrote):

```bash
rm -- "$name-soft.txt"
ln -s "$name-$tag.txt" "$name-soft.txt"
```

Run in `~/oslab-work/lab3/links`. With my values: `rm -- forest-soft.txt` and `ln -s forest-old.txt forest-soft.txt`.

## Explanation

The hard link `forest-hard.txt` is a second name for inode 19143616, the same inode as my original report, so when the report was renamed to `forest-old.txt` it kept that inode and the hard link still read `version 125`. The symbolic link has its own inode and only stores the text `forest.txt`, which Linux looks up again in `links/` every time the link is opened. After the rename no file had that name, so the link was dangling. When `printf` created a new `forest.txt`, that name got a new inode, 19143635, holding `version 180`, and the symbolic link followed the name to it. So the hard link stayed with the original file, while the symbolic link only followed whatever file had the stored name at that moment.

## What My Tests Do Not Prove

`cat` only shows the contents, so "version 125" from two names does not prove they are the same file. A copy would print the same text. Only `ls -li` showing the same inode number (19143616) and link count 2 proves that `forest-hard.txt` and `forest-old.txt` are one file.

## Plus / Challenge (only if you did them)

- Plus: `notes/forest[12].txt` printed `forest1.txt` and `forest2.txt`. `notes/forest[!1]*` printed `forest.log` and `forest2.txt`. I expected only `forest2.txt` for the second one, but `forest.log` also matched because the character after `forest` is `.`, which is not `1`, and the pattern has no `.txt` at the end. `forest1.txt` and `forest12.txt` were left out because they start with `1`, and `.forest.txt` is hidden.
- Challenge: with three names each showed link count 3; after `rm -- one.txt`, `two.txt` and `three.txt` showed 2 and `cat two.txt` still printed `keep me`. The data is gone only when the last name is removed (link count 0) and no program has the file open.
