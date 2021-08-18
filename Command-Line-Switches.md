Below are the available command line switches and their details:

Switch|Parameters|Description|Can be used with|Cannot be used with
----|----|----|----|----
/e<br /> /export|filetype<br /><br />filepath|Exports requirement check results to a file of a certain format:<br />1. CSV: Comma Separated Values, will append without headers to an existing file if one exists.<br />1. TXT: Plain Text File, will always overwrite existing files|/s|/h
/h<br />/help<br />/?|-|Displays a help dialog, then exits|None|All
/s<br /> /silent|-|Does not display the GUI but still runs checks and returns an Exit Code. Exit Code can be obtained using: `(Start-Process WhyNotWin11.exe -PassThru -Wait).ExitCode`|/e|/h
/u<br /> /update|buildtype (optional)|Downloads the latest of a specified build:<br />* Release: Default if no buildtype is specified<br />* Dev: Latest version automatically compiled based on github commits.