# MyAAC TODO

This is a list of things that are planned for MyAAC.
Everyone is welcome to pick anything, implement it, and then create a PR (Pull Request).

Please follow some basic rules

## High Priority (ASAP)
* something is wrong with nickname checking, it allows some special characters to be inserted into database
    * it has been reported by Discord user: anyeor#2665
* there is problem with finding config.lua on linux
    * problem with permissions
    * :: file_exists(config.lua) returns false, even though the file exists
## 0.*

* two factor authentication for TFS 1.x
    * https://github.com/otland/forgottenserver/wiki/Two-factor-authentication
* password strength meter for create account page (improves security)
    * https://elboletaire.github.io/password-strength-meter/
    * https://css-tricks.com/password-strength-meter/
    * https://github.com/MorrisJobke/strengthify
* add some strong password requirements when creating new account
	* minimum one big letter, one small letter, digit and one special character?
	* should be configurable
* better gallery with carousel
    * that is automatically generated from images in images/gallery folder (no need to upload)
* remove original game template, use bootstrap
* upload image function to TinyMCE editor
    * https://www.tiny.cloud/docs-4x/general-configuration-guide/upload-images/
    * https://www.tiny.cloud/docs-4x/advanced/php-upload-handler/
* flags/permissions editor as new tab in accounts editor
    * example flag (for reference): FLAG_CONTENT_MAILER
    * after done: remember to remove "Website Access:" from account tab
* maybe we can move serverInfo page to database (Pages) so it can be edited in Admin Panel (check how far possible)
* cron job run every minute
    * this allows to gather players stats and make some graphs
    * HOOK_SERVER_STATUS_CHANGED
* move gallery Class to libs/gallery.php
* support duplicated vocation names with different ids
  * dragon ball servers tends to have duplicates
* kathrine tickets - show/hide
* CSRF token protection
* guild wars support like in Gesior
* move rest of the pages to Twig: lostaccount, etc.
* separate polls & bugtracker from the base, move to plugins
* cache: option to clear cache completely
* change twig global config variable to config('name') function
	* this fixes when config gets updated at run-time
* change constants: BASE_URL to base_url(), USE_ACCOUNT_NAME to config
* new configurables:
  * login_session_time
  * login_fail_attempts
  * login_fail_attempts
  * account_identity = name,number,email
* optimize plugins.php -> getHooks & getRoutes() merge
* headless install, with console command
* move website from WordPress to github.io
* move demo to separate VPS and allow login to Admin Panel
    * so users can login and see everything in action
* WordPress: Insert Headers and Footers
    * nice example how to inserrt to head, body from Admin Panel
    * can be used to insert Google Analytics tags, HotJar, etc.

# v1.0

v1.0 will be first full stable version, when all TODOs from v0.x will be implemented.

* i18n support (issue #1 on github)
	* use some web-based translation tools
		* most preferably https://weblate.org
* extend forum
	* use avatars or player outfits (configurable)
	* colorful nicknames for different groups
	* profile page
		* change signature
		* update avatar
	* member since (in forum post)
	* better looking pagination (bootstrap) + configurable for each template (look: laravel)
	* go to the last post
	* select icon for the topic
	* forum - thread name instead of id in URL
* change /characters/First+Second to /characters/First_Second
* remove all copy-writed content

# v2
MyAAC v2 will be written completely from scratch using modern technologies.
* use Bootstrap for front end elements
* PHP 7.4 and above required - use PHP 7 & 8 features
* automatic updater of the AAC files (like in WordPress)
* plugin auto-update and check-version
	* needs support from my-aac.org (plugins database)
* proposed structure of folders (to discuss):
	* var/ (variable data - for logs, cache and data)
	* config/
	* bin/
	* public/ (for index.php, images and other public content)
		* js/, css/
		* images/
		* storage/ (all dynamic content like guild images)
	* system/ (for php files, twig views, locales and other classess)
		* views (old templates)
* use separate tables without modifing the OTServ schema (myaac_accounts, myaac_players)
* fundamental changes in Twig:
	* add option to write themes in Twig
* make use of Model/View/Controller (MVC) approach
	* use some modern and fast Routing library
		* most preferably this one (inspired by Laravel) - https://github.com/skipperbent/simple-php-router
* configurable session handler: file, database, php
* change global variables pointing to classes like $db, $cache to Singleton Pattern
* mobile version
	* switch do desktop/mobile version link
	* inside templates/mobile
	* using Mobile_Detect.php library
* new command to install the AAC from command line

# x.x - At any time between (version not specified)
* better news archive with search function (like on the original game website)
* guild wars management (issue #13 on github)
* new lostaccount interface
    * that allows recover by email address
    * look on original game website, they got something there
* preferably configurable (enable/disable) forum TinyMCE editor
* OTAdmin support in Admin Panel
* Export list of plugins as .json or .txt
* apache2, nginx and lighttpd conf like in phpmyadmin
* automated testing & code testing
	* https://codeception.com/quickstart
	* preferably move from Travis CI to GitHub Actions (better integration)
* Mass Actions
    * some interface for this would be nice to have (phpmyadmin commands/queries)
	* https://otland.net/threads/phpmyadmin-commands-to-edit-database.7751/
* suggest name option in create character:
    * https://github.com/nubs/random-name-generator
* server data editor (web based file manager that shows and allows to edit the data folder)
* configurable items storage -> db (slower load&parse, better search) vs cache (faster load&parse, worse search)
* Medoo is a very nice database framework (https://medoo.in/)
* Znote has done nice Powergamers script, let's port it to MyAAC
    * https://github.com/Znote/ZnoteAAC/blob/v2/Lua/TFS_10/revscriptsys/player_history.lua
* better looking email templates
* Achievements System
* Show somewhere all Open Source libraries we are using
    * Preferably in Admin Panel

# Plugin Ideas
* First 100 (x) accounts receive points/pacc
    * limit per IP

# Template Ideas
* add support for menus/color/blank in rest of templates
* https://vikpe.org/archive/arcsin-web-templates/demo/beautiful-day-website-template/
* https://templates.arcsin.se/demo/fluid-solution-website-template/
* https://templates.arcsin.se/demo/transparentia-website-template/
* http://www.css3templates.co.uk/templates/CSS3_skies/index.html