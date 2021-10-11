Below are the available command line switches and their details:

Switch|Parameters|Description|Added|
----|----|----|----|
/e<br /> /export<br /> /format|* filetype<br />* filepath|Exports requirement check results to a file of a certain format:<br />* CSV: Comma Separated Values, will append without headers to an existing file if one exists.<br />* TXT: Plain Text File, will always overwrite existing files|2.4.0|
/f<br /> /force|-|Ignores any OS Environment Incompatibilities, useful for WinPE and other Environments|2.4.1|
/h<br />/help<br />/?|-|Displays a help dialog, then exits. Can **NOT** be used with any other switch|2.4.0|
/s<br /> /silent|-|Does not display the GUI but still runs checks and returns an Exit Code. Exit Code can be obtained using:<br />`(Start-Process WhyNotWin11.exe -PassThru -Wait).ExitCode`|2.4.0|
/sc<br /> /skipcheck|* checkname | Skips specific checks and forces them to return false in export results|Not yet implemented|
/u<br /> /update|* buildtype (optional)|Downloads the latest of a specified build:<br />* Release: Default if no buildtype is specified<br />* Dev: Latest version automatically compiled based on github commits.|2.4.2|