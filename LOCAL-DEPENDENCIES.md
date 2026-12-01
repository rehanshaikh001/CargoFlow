# Plugin files (place in the same folder as index.html)

- jquery.min.js (jQuery 3.7.1)
- lucide.min.js (Lucide UMD build)
- xlsx.full.min.js (SheetJS)
- sweetalert2.all.min.js (SweetAlert2)

Load order in index.html: jQuery, Lucide, SheetJS, SweetAlert2, app.js. All paths use ./ so the site works on GitHub Pages root.
If a file is missing, a red banner at the top of the page names it.
