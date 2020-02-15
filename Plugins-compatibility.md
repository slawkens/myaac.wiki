Here's a list of biggest changes in structure and functions of MyAAC that may require you to define in your plugin manifest json file different minimal MyAAC version to be supported.

You can define the minimum version on which MyAAC plugin can be installed like this: (in your .json file)
```
"require": {
	"myaac": "0.4.3"
},
```

# Versions:
## v0.3.0
* added Twig template engine 
## v0.4.0
* Automatically detect json file in .zip instead of basing on filename (admin panel - plugins installer)
> in this update your plugin json file doesn't need to have anymore the same name as .zipped file. Like my-plugin.zip, then plugin.json location should be plugins/my-plugin.json. From now you can use custom names like my-plugin.zip and plugins/another-name-for-this.json. We still however, advice you to use same name of plugin like the name of .zip file to support older MyAAC versions.
## v0.5.0
* moved .htaccess rules to plain php (index.php)
> This adds new addresses like /account/manage or /account/create
* added option to uninstall plugin
* added option to require specified myaac, php or database version for plugins, without that plugin won't be installed
* added admin panel custom links support - for future plugins. You can hook you menus on plugin install into `myaac_admin_menu` table
## v0.6.1
* new configurable: session_prefix, to allow more websites on one machine (must be unique for every website on your dedicated server!
> You should be using now functions: getSession(key) and setSession(key, value) for dealing with user session data. This way session_prefix will be automatically appended to the session name.
## v0.6.2
* added forums for guilds and groups
* added items.xml loader class and weapons.xml loader class, they're now saved in database, and you can use them in your plugin
## v0.7.0
* moved template menus to database, they're now dynamically loaded
## v0.8.0 (still in development)
* Admin Panel - Modules showed on Dashboard - for example can be statistics
* colorful Menus:
> possibility to define colors and "Open in New Tab" on Template Menus (needs to be supported by Template)
* new configurables:
	* env (Environment)
	* account_create_auto_login (Auto Login after Create Account - Registration)
	* account_create_character_create (Create Character directly on Create Account page) (@tobi132)
	* footer_show_load_time (display load time of the page in the footer)
	* database_socket (Connection via Unix Socket)
	* database_persistent (Database Persistent Connection)
	* database_log (Logging of Database Queries)
	* admin_panel_modules (Modules displayed in Admin Panel Dashboard)
	* status_timeout, status_interval
	* smtp_debug (More info about SMTP errors in error.log)
	* team_display_outfit (Display outfit of the team members on teams page)
	* highscores_balance (Display highscores by balance)
	* character_name_min/max_length (Minimum and maximum length of character name)
	* characters.deleted (display deleted characters on characters page)
* comments are now allowed inside plugin json file (php style)
* new require options for plugins: (look into example.json)
	* require database version, table or column of the MyAAC schema
	* require php-extension
* new hooks: LOGIN, LOGIN_ATTEMPT, LOGOUT, HOOK_ACCOUNT_CREATE_*
* $cache variable was removed, use ```$cache = Cache::getInstance()``` instead
* new functions:
	* config($key), configLua($key)
	* clearCache()
	* OTS_Account:
		* getCountry()
		* setLastLogin($lastlogin) (@Leesneaks)
		* setWebFlags(webflags) (@Leesneaks)
	* OTS_Player:
		* getAccountId()
		* countBlessings() (@Leesneaks)
		* checkBlessings($count) (@Leesneaks)
	* is_sub_dir (in system/libs/plugins.php)
	* Twig:
		* getPlayerLink($name, $generate = true)
	* removed SQLquote and SQLquery from OTS_Base_DB
	* Add optional $params param into log_append (will log arrays)