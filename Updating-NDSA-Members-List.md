The [NDSA Member webpage](https://ndsa.org/members-list/) is dynamically generated from data files that themselves are generated from a Google Sheet. The Google Sheet is originally populated by members themselves when applying.

**This wiki page assumes the [feature/rake_refactor branch](https://github.com/clirdlf/ndsa.org/tree/feature/rake_refactor) has been merged into the [gh-pages branch](https://github.com/clirdlf/ndsa.org/tree/gh-pages).**

## Updating Data Files for the Member List and Map
1. Review new members on Google Sheet and check address for accuracy. The address needs to be plottable on a map.
   - Make sure the new member's `active` field is set `TRUE` (ALL CAPS) or the rake tasks will skip over them.
1. Refresh your local copy of the ndsa.org repository.
   - Navigate the your  local repository on the command line.
   - `git pull && git checkout gh-pages`
1. First time steps. 
   - In order to run these updates, you will need to have ruby installed.
   - You will also need to install the necessary gems by running:
     - `bundle install`
   - Create a file called `.env` in the root of your repository and asked someone who has performed these updates for the SPREADSHEET_KEY. You will need to save this value to this file.
1. Run the following rake tasks  to extract information from the Google Sheet as data files.
   - `rake convert:table_data` to extract members and generate `data\members.json`.
   - `rake convert:members_map` to extract lat/long coordinates and generate `data\member_map.js`
1. Find coordinates for new members. There are options for this.
   - Run `rake geocode:empty` to query the geocoder API with the member address for coordinates. This will update `data\member_map.js`. If the coordinates cannot be found, it may fallback to the city or nothing at all. **The map will not function without coordinates for all members.**
     - Please update the Google Sheet with lat/long coordinates for future updates.
     - If you the map disappears from the website, you may have bad data in `data\member_map.js`. You can confirm this by inspecting the member-list page for JavaScript errors and looking for something like "Uncaught Error: Invalid LatLng object: (undefined, undefined)".
   - Manually look up the coordinates.
     - Use the geocoder command line tool. You may need to experiment with form of address, punctuation, and postal code. E. g. `geocode 3155 Cote-de-Liess Montreal Canada`
     - Use Google Maps to find the exact location. Right-click on the location and choose "what's here" to see the coordinates. Note: Google's notation is usually inverse of the order on the Google Sheet, i.e.  Latitude, Longitude instead of Longitude, Latitude.
     - For either manual solution, update the Google Sheet with the correct coordinates for future updates.
     - `rake convert:members_map` to extract lat/long coordinates and generate `data\member_map.js`
1. Optionally, you can preview your changes before committing and pushing them.
   - `jekyl serve -l`
   - In a browser, visit [http://localhost/member-list/](http://localhost/member-list/).
1. Commit your changes and push them to GitHub.
   - `git commit -am "Added [organization] to the members-list page"`
   - `git push`

### Related rake tasks:
-  `rake`
   - Running just `rake` is a general website update task and will perform:
     - `rake geocode:empty`
     - `rake convert:table_data`
     - `rake convert:members_map`
     - `rake convert:checksums` (Generates checksums for files in the `documents` directory.)
     - `rake import:rss` (Imports new NDSA blog posts published at [https://diglib.org](https://diglib.org).)
- `rake geocode:all`
   - This rake task will attempt to find coordinates for all members in the Google Sheet, not just ones without coordinates. **Note: If you have manually looked up precise coordinates, this may results in less precise results.**