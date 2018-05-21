Welcome to the WaybackEverywhere addon/extension wiki!

What is Wayback Everywhere?
Wayback Everywhere is a browser extension/addon that allows you to automatically redirect all pages to Internet Archive's Wayback Machine except the site (domains) that are in 'Excludes' List.

Examples:

http://example.org --> https://web.archive.org/web/2/https://example.org.
If http://gnu.org is in 'Excludes' List --> http://gnu.org
Over time (perhaps a few days of usage..), you can build this 'Excludes' list to suit your browsing habits. More information on 'Excludes' list available here Exclude List

Features
Popup menu - Use the Popup menu to add/remove site from Excludes list, temporarily disable WaybackEverywhere addon and open Settings and Help Pages. More information on Popup Menu available here Popup Menu
Automatic Detection of Wayback Machine Site's Error Messages - Addon tries to detect messages displayed by Wayback Machine and either Saves a available page to Wayback or Adds the site to Exclude list based on the error message. More information on Automatic Detection of WM Error Messages available here Auto-detect Wayback Machine Error Messages
Settings Page - Settings page allows you to add or remove a site from the excludes list, and also do factory reset. If you are interested, you can enable console logging from here. More information on Popup Menu available here Settings Page
Auto-enable Reader mode for Archived pages - From settings page, enable the option to automatically open "Reader mode" for archived pages which support Firefox's reader mode.
Load all links in a archived page as new tabs - From Settings page, enable the option to open all links of an archived page based on a "selector" that user enters in popup menu - intended to be used for opening all "chapters" in new tabs when reading a html book format pages. Example : Wikisource or wikibooks. EXPERIMENTAL FEATURE disabled by default.
Auto-Detect Wayback Machine Error Messages
Auto-Save Page to Wayback Machine - When WaybackMachine site throws error message that says "This page is available on the web, save this page to Wayback to make it more complete", the addon automatically loads the Save page url as https://web.archive.org/save/
Auto-add to Excludes List - When Wayback Machine site throws error message that says it cannot load a page due to the site being excluded from Wayback Machine or if the site excluded itself from Wayback using Robots.txt file, the addon automatically detects this error message and puts the site (domainname) in Excludes list. And then it loads the live webpage. This helps the user to build her Excludes list Automatically over few days of usage.


