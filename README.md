phpBB 3.2+ style for the [Rainmeter Forum](http://forum.rainmeter.net). Created by Arty (Vjacheslav Trushkin), http://www.artodia.com/, Modified by Gabriel Fischer

The directory structure matches a phpBB installation:

- `ext/` contains the extensions, grouped by vendor and extension name.
- `styles/rainmeter/` contains the Rainmeter style, based on Elegance and styled to match the Rainmeter website.

Copy these directories into the phpBB installation root. Both styles require the parent `prosilver` style. Install Rainmeter under **Customise → Install Styles** in the phpBB administration panel. Rainmeter follows the browser's light or dark preference.

Run `npm install`, then `npm run build` to compile style.
