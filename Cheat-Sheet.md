# Cheat Sheet

Handy commands, terminal statements, etc...

## ZIP your images out for easier download

From a Terminal, type:

```bash
cd ~/disco-diffusion
zip -r downloads.zip ~/disco-diffusion/images_out
```

`download.zip` should appear in your `disco-diffusion` folder.  Right-click and pick Download.

## Handling filenames with spaces

Filenames with spaces and other special characters (`'`, '"', '*', etc...)  are "escaped" with a `\` character in front of them.  For example, if you had a folder called `dungeons and dragons` and wanted to `zip` that folder, you would type the command similar to this:

```bash
zip -r downloads.zip ~/disco-diffusion/images_out/dungeons\ and\ dragons
```