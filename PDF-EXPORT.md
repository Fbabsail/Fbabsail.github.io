# Portfolio PDF

The footer’s **Download as PDF** link downloads `Faris_Babsail_Portfolio.pdf`, a ten-page portfolio that works without JavaScript. The Resume link opens a separate document.

The PDF leads with Rocket Catcher, Cognate, and FactoryOS, followed by the other selected projects and experience. Text is selectable, fonts are embedded, and project and contact links are clickable.

To rebuild the PDF, run `python tools/build_portfolio.py` with ReportLab and Pillow installed. The script uses Georgia from the standard Windows or macOS font path. Set `GEORGIA_FONT` to the font file on other systems. Noto Sans is supplied in `vendor/`. Render and inspect each page before committing the revised PDF.

The old `portfolio-pdf.js`, `portfolio-pdf-layout.js`, and dynamic-export tests are retained as legacy source but are no longer loaded or used by the site.
