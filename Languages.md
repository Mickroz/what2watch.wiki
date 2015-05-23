# Languages
w2w provides a simple language system which comes from phpBB.
languages come with the following structure.
en (2 letter language code)
- iso.txt (text file containing long name of language)
- lang.php

lang.php should be utf-8 no BOM and code should contain all english language variables translated.

# Plugins languages
If you want to use your own language variables you should add them in your plugin dir and include them in your plugin file, for example:
plugin.php
lang_en.php

lang_php should look like this:
`<?php`
`/**`
`* DO NOT CHANGE`
`*/`
`if (!defined('IN_W2W'))`
`{`
	`exit;`
`}`

`if (empty($lang) || !is_array($lang))`
`{`
	`$lang = array();`
`}`

`$lang = array_merge($lang, array(`
	`'VARIABLE'	=> 'English translation',`
`));`

`?>`
if you have multiple language files, you can include them using the $language variable, which holds the 2 letter language code, for example:
`$file = 'lang_' . $language . '.php';`
`include($file);`
this way it would include the selected language file, remember to always use the english language as default if you only use 1 file.
now you can use $lang['VARIABLE'] in your plugin code and it would translate to 'English translation'