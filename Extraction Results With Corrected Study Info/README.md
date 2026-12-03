# Extraction Results With Corrected Study Info

This folder is a copy of the model extraction results (`Excel File of Results Without Source` in each dataset folder), 95 files in the same dataset folders.

Only 20 cells in the `Study_Characteristics` sheet of 12 files are different from the original. Each was checked against the article (page images for scanned papers) and set to what the article prints:

- Filled from the article: text4-3 title, authors, year, journal; text4-10 title; text4-41 journal; text6-2 authors, year, journal; text6-8 country.
- Typos corrected: text4-10 authors (order and accents), text4-14 Dellva, text4-15 Frankenberg, text4-15 year 1973, text4-15 journal Acta, text4-23 Breier, text4-38 Akira / Uchida, text4-40 author line, text4-43 title Tranquillizing, text4-47 Soni.

`corrected_cells.csv` lists every changed cell with the old value, the new value and where it is printed in the article.

Not changed: text3-1 journal and text4-16 year, because the article does not print them.

All other sheets, rows and cells are the same as the original model output. The original files are unchanged in their own folders.
