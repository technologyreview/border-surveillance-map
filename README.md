# **Border surveillance tower map**

This project is an interactive map showing US Customs and Border Protection (CBP) surveillance towers along the US-Mexico border and the locations where human remains have been found within range of them. It was built by [MIT Technology Review](https://www.technologyreview.com/) as part of an investigation into AI-powered border surveillance.

* [Border towers surveillance investigation](https://www.technologyreview.com/2026/09/21/1144166/border-towers-surveillance-investigation/)  
* [Interactive map](https://www.technologyreview.com/border-map/)  
* [How we built the database and matched towers to remains](https://www.technologyreview.com/2026/09/21/1144161/border-towers-surveillance-methodology/)  
* [Map database (Google Sheets)](https://docs.google.com/spreadsheets/d/17tLQH3PAJMHbnKv6LzSqwgpxrISENRsxbwq5LZWCMfg/edit?usp=sharing)

## **About this project**

The map is a single, self-contained web page (`index.html`). When it loads, it pulls the project’s spreadsheet data and plots the following items:

* **Surveillance towers**, color-coded by type:  
  * **Autonomous Surveillance Towers (AST)**: AI- and radar-enabled video towers (made by Anduril).  
  * **Integrated Fixed Towers (IFT)**: radar-enabled video towers (made by Elbit).  
  * **Remote Video Surveillance System (RVSS) towers**: video-enabled towers (managed and upgraded by General Dynamics).  
* **Locations where human remains were found**, along with details from the source records when available.  
* **Matches** between towers and remains, drawn as lines when you select a tower or a set of remains.

The spreadsheet contains the full set of available information for each case, not all of which is visible on the map. In the spreadsheet, each row represents one match between a set of remains and a surveillance tower. 

The spreadsheet columns contain information including the following:

* **Distance vetting**: Categorization of locations where human remains were recovered according to the surveillance distance thresholds of nearby towers.  
* **Match type**: The results of MIT Technology Review’s topographical analysis for the match, judging whether there was a clear line of sight, unobstructed by terrain, from the tower to where the remains were found.   
  * **Sighted (all heights)** means that there was an unobstructed line of sight at both our low and high estimates for tower height.   
  * **Sighted (max height only)** means that there was an unobstructed view only from the highest tower height.   
  * **In-range** means the remains were in the surveillance range but the sightline was obstructed.  
* **Match ID:** A unique identifier for each remains-tower pair.  
* **Distance**: Distance from the remains to the tower in miles.  
* **Tower ref**: A unique identifier for each tower.  
* **Tower first observed**: The earliest date we could confirm the tower was present. This verification was overwhelmingly done with satellite imagery, but some were done based on records from people who saw a tower in person.  
* **Tower last observed**: When the tower was last observed, if it is no longer present.  
* **Remains TR case number**: A unique identifier for each set of remains.  
* **Remains local case number**: The case number for the set of remains from the relevant law enforcement agency or medical examiner, if available.

## **Getting started**

### **Run the map locally**

**Requirements**

* A modern web browser  
* An internet connection (the page loads Leaflet and Mapbox GL JS from CDNs, plus map tiles and data)  
* Any simple web server, such as Python 3's `http.server` module or one built using Node.js  
* A [Mapbox access token](https://docs.mapbox.com/help/getting-started/access-tokens/)  
* A URL that serves your copy of the data 

**Steps**

1. Clone this repository:

    ```sh
     git clone <https://github.com/technologyreview/border-surveillance-map.git>
     cd border-surveillance-map
    ```

2. Fill in the three placeholder values in `index.html`. The map won’t show data or a base map until you do. (See below for details.)

3. Serve the folder with a local web server. Opening `index.html` directly from disk (`file://`) is not recommended because the page fetches data from a remote URL.

    ```sh
     # Python 3
     python3 -m http.server 8000
    
     # or Node.js
     npx serve .
    ```

4. Open [http\://localhost:8000](http://localhost:8000) in your browser. (If you used `npx serve`, it prints the address to use.)

There are no required packages and no build process. The map itself (HTML, CSS, and JavaScript) is all in `index.html`. The only other files it uses are the Mapbox style files in the `mapbox/` folder.

### **Fill in the placeholders**

`index.html` ships without the keys and URLs that the original map uses. Three values are marked with a `%%` on each side. You need to replace each one, **including the `%%` characters**, with your own value. Keep the single quotes around the value.

| Placeholder | Where to find it in `index.html` | What it’s for |
| ----- | ----- | ----- |
| `%%LIVE_DATA_URL_HERE%%` | `var LIVE_DATA_URL = '...';` near the start of the main script | URL that returns the spreadsheet data |
| `%%YOUR_MAPBOX_ACCESS_TOKEN_HERE%%` | `accessToken: '...'` inside the `L.mapboxGL({ ... })` call | Mapbox public access token |
| `%%YOUR_MAPBOX_STYLE_URL_HERE%%` | `style: '...'` inside the `L.mapboxGL({ ... })` call | Mapbox style for the base map: `mapbox/style.local.json` or your own `mapbox://styles/...` URL (see Map styles) |

Search the file for `%%` to find all three. When you’re done, searching for `%%` should find nothing.

#### **1\. `%%LIVE_DATA_URL_HERE%%`: the data URL**

The map fetches its data from this URL. It expects the response to be a Google Sheet in the [Google Visualization API](https://developers.google.com/chart/interactive/docs/dev/implementing_data_source) JSON format (the plain JSON, or the JSONP-wrapped version Google returns by default).

1. Make a copy of the [map database](https://docs.google.com/spreadsheets/d/17tLQH3PAJMHbnKv6LzSqwgpxrISENRsxbwq5LZWCMfg/edit?usp=sharing) in your own Google account (**File → Make a copy**).

2. Click **Share** and, under **General access**, choose **Anyone with the link** with the role **Viewer**.

3. Find your **sheet ID** and the **name of the tab** that holds the data. The sheet ID is the string in the sheet’s normal address (the one you see when you open the sheet to edit it) between `/d/` and `/edit`. It is usually about 44 characters long and starts with `1`.

4. Build the URL and use it as the value of `LIVE_DATA_URL`:

    ```
    <https://docs.google.com/spreadsheets/d/><YOUR_SHEET_ID>/gviz/tq?tqx=out:json&headers=1&sheet=<YOUR_TAB_NAME>
    ```

   For example: `var LIVE_DATA_URL = '<https://docs.google.com/spreadsheets/d/abc123/gviz/tq?tqx=out:json&headers=1&sheet=Matches>';`

   The first row of the tab must contain the column names. Replace spaces in the tab name with `%20`. Tab names are case-sensitive.

   To check the URL before you use it, open it in a private or incognito browser window (so you’re not signed in to Google). It should show or download text that starts with `/*O_o*/ google.visualization.Query.setResponse(`. If Google says the file doesn’t exist or asks you to sign in, check the sharing settings and the sheet ID from steps 2 and 3\.

#### **2\. `%%YOUR_MAPBOX_ACCESS_TOKEN_HERE%%`: the Mapbox access token**

1. Create a free account at [mapbox.com](https://www.mapbox.com/) and open the [access tokens page](https://account.mapbox.com/access-tokens/).  
2. Create a new **public token**. It starts with `pk.`.  
3. Paste it as the value of `accessToken`.

Never use a secret token (one that starts with `sk.`) in this file. Anyone who views the page can read the token. Use the **URL restrictions** setting for your token in your Mapbox account to limit it to the addresses where you host the map. While you’re developing, include the address your local server uses. (For example, `http://localhost:8000`.)

#### **3\. `%%YOUR_MAPBOX_STYLE_URL_HERE%%`: the Mapbox style**

The value can be either of these:

* **A file in this repository.** Use the path to the local style file, `mapbox/style.local.json`, so the style loads from your local server and you don’t have to upload anything. See Map styles, below.  
* **A style in your Mapbox account.** Use a style URL in the form `mapbox://styles/<username>/<style-id>`. You can get one by uploading `mapbox/style.json` to Mapbox Studio, or by using a style you already have. In Studio, open the **Styles** list, click the menu (**…**) next to a style and choose **Share** to copy its **Style URL**. A style built from a Mapbox Streets–based style works best, because the map also adds its own place labels using the `mapbox.mapbox-streets-v8` tileset.

Whichever you choose, the page still needs your Mapbox access token (placeholder 2). If the style or token is wrong, the base map is blank or shows a Mapbox error.

## **Map styles**

The repository includes two versions of the map’s Mapbox style in the `mapbox/` folder:

| File | Use it when | How |
| ----- | ----- | ----- |
| `mapbox/style.local.json` | You want to run the map from a local server without uploading anything to Mapbox. | Set the style placeholder to `mapbox/style.local.json`. |
| `mapbox/style.json` | You want the style in your own Mapbox account (for example, to edit it in Mapbox Studio). | Upload it to Studio, then set the style placeholder to your new `mapbox://styles/...` URL. |

Both files describe the same map: the Mapbox Standard basemap with custom colors, satellite imagery, terrain, the border line, and a few labels. `style.json` is the unmodified Mapbox Studio export. `style.local.json` is a copy with some settings specific to MIT Technology Review’s mapbox account taken out.

The style’s `sprite` setting points to `mapbox://sprites/sarnett/cmtd0fmqa005v01s9hk1a3jdz/ekhs3dcuv5r9q7oec7g99s8qj`, a fixed (immutable) sprite in the original account’s public style. It’s readable with any Mapbox token and is used only for the single `marker` icon on glacier labels. If it ever becomes unavailable, the map will still work but glacier labels will lose their icon. You can remove the `sprite` line and the `icon-image` setting on the `natural-label-glacier` layer if you don’t want the dependency.

**Option A: Use the local style**

1. Set `style` in `L.mapboxGL({ ... })` to `'mapbox/style.local.json'`.  
2. Serve the folder with a local web server, as described above. The path is relative to `index.html`, so serve the repository’s top-level folder. If the browser can’t find the file, use the full address instead, such as `http://localhost:8000/mapbox/style.local.json`.  
3. The style still loads Mapbox’s tiles, satellite imagery, terrain and Standard basemap, and a sprite (icon image set) from Mapbox, so your access token is required and map loads count against your Mapbox usage.

**Option B: Upload the style to your Mapbox account**

1. In [Mapbox Studio](https://studio.mapbox.com/), on the **Styles** page, click **Upload style** (next to **New style**) and choose `mapbox/style.json`.  
2. Open the new style and, if Studio reports a missing image, click **Images → Upload SVG Image** and add `mapbox/sprite_images/marker.svg`. It’s the only image the style uses.  
3. Click **Share** and copy the **Style URL** (`mapbox://styles/<your-username>/<style-id>`). Use it as the value of the style placeholder.  
4. If the style is private, make sure your access token is allowed to read it.

The upload steps follow Mapbox’s documentation for [transferring styles between accounts](https://docs.mapbox.com/help/dive-deeper/transfer-styles-between-accounts/). 

### **Label fonts**

The place labels that the map adds (cities, towns, states, and countries) get their fonts from the `LABEL_FONTS` setting, just above the `L.mapboxGL({ ... })` call in `index.html`. It has three entries, `roman`, `medium`, and `bold`. Each is a Mapbox font stack: The first font is used wherever it has a character, and the following fonts supply any characters the first one lacks.

The defaults are `Roboto Regular`, `Roboto Medium`, and `Roboto Bold`, with `Arial Unicode MS` as the backup. They come from Mapbox’s public font library, so they work with any access token.

Every font named in `LABEL_FONTS` must be available through your map style’s `glyphs` URL, or these labels won’t render. If you change them, use fonts from Mapbox’s library or upload your own in Mapbox Studio (**Fonts → Upload new font**).

## **License**

**Code.** The HTML, CSS, and JavaScript written for this project (in `index.html`) is released under the [MIT License](https://opensource.org/license/mit). Copyright © MIT Technology Review. You may use, copy, modify, and distribute it, as long as you keep the copyright notice and license text.

**Data.** The compiled map database is made available under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit “MIT Technology Review” and link to the [story](https://www.technologyreview.com/2026/09/21/1144166/border-towers-surveillance-investigation/). The license covers our compilation and analysis. The underlying records of remains come from third-party sources and may be subject to those sources’ own terms.

**What is not covered by these licenses**

* **Fonts.** This repository doesn’t include any font files. The page’s own text uses Arial, with Roboto or the system monospace font for a few elements (these display only if installed on the visitor’s device), and the map’s place labels use Roboto from Mapbox’s font library. The published MIT Technology Review map used the commercial Neue Haas Grotesk typeface, which is not open source and isn’t licensed for reuse under this repository’s license.  
* **Logos and branding.** The MIT Technology Review name and logo are trademarks and are not licensed for reuse. Remove or replace them if publishing a modified version.  
* **Third-party libraries and services.** These retain their own licenses and terms.  
  * [Leaflet](https://leafletjs.com/): BSD 2-Clause License.  
  * [mapbox-gl-leaflet](https://github.com/mapbox/mapbox-gl-leaflet): ISC License. A customized copy is embedded in `index.html`.  
  * [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) 3.x: Not open source. Use is governed by the [Mapbox Terms of Service](https://www.mapbox.com/legal/tos), and requires your own access token.  
  * The Mapbox style files in `mapbox/` (`style.json` and `style.local.json`): A Mapbox Studio style based on Mapbox Standard, covered by the terms in `mapbox/license.txt` and the [Mapbox Terms of Service](https://www.mapbox.com/legal/tos). The Mapbox-provided icons in `mapbox/sprite_images/` are CC0.  
  * Mapbox maps and place labels: © Mapbox and © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Your use is subject to your own Mapbox account’s terms.

## **Libraries and tools**

This project was built using the following tools:

* [Leaflet](https://leafletjs.com/) 1.9.3  
* [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) 3.9.0, bridged into Leaflet with a customized copy of [mapbox-gl-leaflet](https://github.com/mapbox/mapbox-gl-leaflet)  
* [Mapbox](https://www.mapbox.com/about/maps/) base map and place labels

