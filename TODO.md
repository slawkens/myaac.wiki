# MyAAC TODO

## 0.*

* two factor authentication for TFS 1.x
    * https://github.com/otland/forgottenserver/wiki/Two-factor-authentication
* password strength meter for create account page (improves security)
    * https://elboletaire.github.io/password-strength-meter/
    * https://css-tricks.com/password-strength-meter/
    * https://github.com/MorrisJobke/strengthify
* better gallery with carousel
    * that is automatically generated from images in images/gallery folder (no need to upload)
* upload image function to TinyMCE editor
    * https://www.tiny.cloud/docs-4x/general-configuration-guide/upload-images/
    * https://www.tiny.cloud/docs-4x/advanced/php-upload-handler/
* load NPCs into file/cache or database, and disallow creating players with NPC names
* flags/permissions editor as new tab in accounts editor
    * example flag (for reference): FLAG_CONTENT_MAILER
    * after done: remember to remove "Website Access:" from account tab
* maybe we can move serverInfo page to database (Pages) so it can be edited in Admin Panel (check how far possible)
* cron job run every minute
    * this allows to gather players stats and make some graphs
    * HOOK_SERVER_STATUS_CHANGED
* support duplicated vocation names with different ids
* kathrine tickets - show/hide
* csrf token protection
* guild wars support like in Gesior
* move rest of the pages to Twig: lostaccount, etc.
* separate polls & bugtracker from the base, move to plugins

# 1.0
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
* remove tibiacom template, and include it as a plugin
* add some strong password requirements when creating new account
	* minimum one big letter, one small letter, digit and one special character?
	* should be configurable
* change /characters/First+Second to /characters/First_Second
* remove all copy-writed content

# 2.0
* use bootstrap (https://getbootstrap.com/) for front end elements
* minimum PHP 7.0.0 required - use PHP 7 features
	* remove cache engines that are not supported by this version of PHP
* remove signatures, creature images (make a separate plugins for them) - this way we save 2.5mb of space
* automatic updater of the AAC files (like in WordPress)
* plugin auto-update and check-version
	* needs support from my-aac.org (plugins database)
* remove gesior backward support
* remove compat functions
* remove $template['link_*']
* folder restructure:
	* var/ (variable data - for logs, cache and data)
	* config/
	* bin/
	* public/ (for index.php, images and other public content)
		* js/, css/
		* images/
		* storage/ (all dynamic content like guild images)
	* system/ (for php files, twig views, locales and other classess)
		* views (old templates)
* rename templates to themes as templates is meant to be used for twig templates
* change gifts_system to shop_system configurable
* move most used options in system/templates dir to separate directories (more transparent)
* move database fields to separate tables without modifing the OTServ schema (myaac_accounts, myaac_players)
* fundamental changes in Twig:
	* add option to write themes in Twig
	* change twig global config variable to config('name') function
		* this fixes when config gets updated at run-time
	* change constants: BASE_URL to base_url(), USE_ACCOUNT_NAME to config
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
* support for .yml plugin file specification

# x.x - At any time between (version not specified)
* better news archive with search function (like on tibia.com)
* guild wars management (issue #13 on github)
* preferably configurable (enable/disable) forum TinyMCE editor
* OTAdmin support in Admin Panel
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

# Plugin Ideas
* First 100 (x) accounts receive points/pacc
    * limit per IP

# Template Ideas
* add support for menus/color/blank in rest of templates
* https://vikpe.org/archive/arcsin-web-templates/demo/beautiful-day-website-template/
* https://templates.arcsin.se/demo/fluid-solution-website-template/
* https://templates.arcsin.se/demo/transparentia-website-template/
* http://www.css3templates.co.uk/templates/CSS3_skies/index.html