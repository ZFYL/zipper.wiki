In this file i describe the functions which are accessible if you include the zipper.php to your code

## zfyl_zipper_mode_show_only
1. **zfyl_zipper_mode_show_only**(_string_ $dir, _string_ $comparedate, _string_ $until_date, _string_ $skip_pathes)

******Returns a formatted string which is an html table where the first column is the filepath the second is the date last modified.******

* string $dir
The absolute path on server, to directory to find files
* string $comparedate
From date and time in format [`Y-m-d H:m:s`](example: 2017-08-14 18:08:35).
* string $until_date
Until date and time in format [`Y-m-d H:m:s`](example: 2017-08-14 18:08:35).
* string $skip_pathes
Semicolon separated Regex patterns to skip folders

### Directory
As on the index.php you can see the default path is set the current path of the index.php along with zipper.php. This directory is based on the php core function `getcwd();`. So if you confused how to define the path to find, you can just `echo getcwd();` in any file along with the zipper.php and based on that you can setup any path accessible on the server.

### Comparing dates
The $comparedate and $until_date must be such, that php `strtotime()` function can recognize them.

### Skip pathes with RegEx
Every file with its full path and last modification date is put in an array. And based on this parameter the function will skip all files which full directory tree includes the given regex patterns.

Example:

_Files full pathes:_
`/var/www/session/kl598632.s`
`/var/www/cache/temp_img589.png`
`/var/www/demo/index.php`

_Pattern in_ `$skip_pathes = "session;cache";`

_Result:_ `/var/www/demo/index.php`

## zfyl_zipper_mode_default
2. **zfyl_zipper_mode_default**(_string_ $dir, _string_ $comparedate, _string_ $until_date, _string_ $skip_pathes)

******Returns a string in which files which fall in the modification date range, separated by semi-colon******

* string $dir
The absolute path on server, to directory to find files
* string $comparedate
From date and time in format [`Y-m-d H:m:s`](example: 2017-08-14 18:08:35).
* string $until_date
Until date and time in format [`Y-m-d H:m:s`](example: 2017-08-14 18:08:35).
* string $skip_pathes
Semicolon separated Regex patterns to skip folders

The same rules apply as to **zfyl_zipper_mode_show_only**.

