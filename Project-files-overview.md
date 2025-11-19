# Project files overview

This guide is meant to explain the project structure in case you want to edit the files, or you want to learn how to organize a similar project of yours. It assumes you have basic knowledge in graphic design (both raster and vector), but have no prior experience of working with github.

## What is github and why use them for a graphic design project

Github is an internet website which lets you store project files online. Unlike google drive it comes with infrastructure that sorrounds the project - users can participate in discussions, you can create wiki pages (like the one you are reading right now) and more.

Additionally, history of changes to the project are remembered, so that you can go back to the state that got overwritten. Although storing large files like `png` can take up a lot of disc space, text-based `svg` files are stored very effectively, making it a great place to host project like that.

You can browse and download separate files or download the whole project as `zip`.

![github_files](https://github.com/user-attachments/assets/29ff4a94-4b85-4085-b562-23b9b2167b2a)

if you are here only for the illustrations, you can just browse and save them separately. If you intend to work on the `svg` pages on the other hand, you will have to download the whole `zip`, as the files reference each other. Let me explain how that works.

## Understanding the relations between the files

All illustrations are raster `png` files, while page compositions are vector `svg`'s. I used [krita](https://krita.org) and [inkscape](https://inkscape.org) (both free and open-source software) respectively to create them, but you can use any other software of your liking to make edits.

`svg` format allows to **reference raster images inside the files**. Instead of embedding the large `png`'s files in `svg`, one can provide the relative path inside the `svg`. It tells the program from where on your disc to load the image.

We can use that feature to avoid duplicating information, and to simplify updating the files later. **One illustration can be referenced in many `svg` files** without taking additional space for each use. Modifying the `png` file, causes it to update in each `svg` automatically, as long as the file name remains unchanged.

## Structure of the project

This is the simplified project structure:

```
.
├── sprites
├── pages
│   ├── 1-9
│   └── showcase
└── assets
```

- sprites - contains all the illustrations referenced by `svg` files
- pages - contains `svg` documents that are a final product
- 1-9 - contains pages with cards to print. More directories like that can appear in the future
- showcase - pages that serve as marketing material
- assets - `svg` files that are referenced multiple times by the pages

## Exporting to pdf

If you plan to print the pages, you will have to export them to `pdf` first. I have decided to keep every page a single `svg` document to speed up opening them, and allow more versatility in deciding which pages to include in the document to print.

### Windows

Currently there is no automated way of exporting multiple `svg` files. You will have to manually open and export each file to `png` or `pdf`, and then merge them with any software. There are websites that can do it for free.

### Linux

You can use `./to_pdf.sh` script I wrote to export multiple pages to `png` files and merge those into a single `pdf`. All the `png` files can be extracted from `cache` directory the script creates:

1. Install `convert` and `inkscape`
2. Open `./to_pdf.sh` file in the top-most directory and make sure the **inkscape path** and desired dpi are correct
3. Run the script providing pages you want to include as arguments

For example, to export the pages with cards run:
```bash
./to_pdf.sh ./pages/6_x_1-9/goblins.svg ./pages/6_x_1-9/kobolds.svg ./pages/6_x_1-9/nagas.svg ./pages/6_x_1-9/arachnae.svg ./pages/6_x_1-9/tieflings.svg ./pages/6_x_1-9/harpies.svg
```
And to export promotional materials:
```bash
./to_pdf.sh pages/showcase/trios/1_goblins_a.svg pages/showcase/trios/2_goblins_b.svg pages/showcase/trios/3_goblins_c.svg pages/showcase/trios/4_kobolds_a.svg pages/showcase/trios/5_kobolds_b.svg pages/showcase/trios/6_kobolds_c.svg pages/showcase/trios/7_nagas_a.svg pages/showcase/trios/8_nagas_b.svg pages/showcase/trios/9_nagas_c.svg pages/showcase/trios/10_arachnae_a.svg pages/showcase/trios/11_arachnae_b.svg pages/showcase/trios/12_arachnae_c.svg pages/showcase/trios/13_tieflings_a.svg pages/showcase/trios/14_tieflings_b.svg pages/showcase/trios/15_tieflings_c.svg pages/showcase/trios/16_harpies_a.svg pages/showcase/trios/17_harpies_b.svg pages/showcase/trios/18_harpies_c.svg
```

If the script does not work, try the troubleshooting advice in `./to_pdf.sh` file. The manual way described in the windows section should work too.