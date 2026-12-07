## Remove image margin

```sh
magick input.png -fuzz 0% -trim +repage output.png
```

Here the 0% `fuzz` means *not even a minimal color variation* from the ==top-left== pixel.

## Extract pages from pdf to image

### Extract a single page

```sh
magick -density 300 "input.pdf[0]" page-1.png
```

### Extract a range of pages

Eg. pages 1 to 5

```sh
magick -density 300 "input.pdf[0-4]" page-%02d.png
```

### Extract specific, non-sequential range of pages

Eg., pages 1, 3 and 6

```sh
magick -density 300 "input.pdf[0,2,5]" page-%02d.png

```

### Extract all pages into separate images

```sh
magick -density 300 input.pdf -background white -alpha remove -alpha off page-%03d.png
```

- **`-density 300`**: Sets the resolution (DPI) before reading the PDF. The default is 72 DPI, which often looks blurry.

- **`-background white -alpha remove -alpha off`**: Prevents transparent PDF backgrounds from turning black when converted to formats like JPG.

- **`%03d`**: Formats the output filenames with sequential, zero-padded numbers (`page-000.png`, `page-001.png`, etc.).
- 