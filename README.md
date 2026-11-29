phpBB 3.2+ style for the [Rainmeter Forum](http://forum.rainmeter.net). Created by Arty (Vjacheslav Trushkin), http://www.artodia.com/, Modified by Gabriel Fischer


The directory structure matches a phpBB installation:

- `ext/` contains the extensions, grouped by vendor and extension name.
- `styles/elegance/` contains the Elegance style.

Copy these directories into the phpBB installation root. The style requires the parent `prosilver` style.

Run `npm install`, then `npm run build` to generate `styles/elegance/theme/stylesheet.css`. Run `npm run watch-css` to rebuild it as you edit the Sass files.
