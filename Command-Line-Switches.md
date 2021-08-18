Below are the available command line switches and their details:

Switch|Parameters|Description|
----|----|----|
/e<br /> /export|* filetype<br />* filepath|Exports requirement check results to a file of a certain format:<br />* CSV: Comma Separated Values, will append without headers to an existing file if one exists.<br />* TXT: Plain Text File, will always overwrite existing files|
/h<br />/help<br />/?|-|Displays a help dialog, then exits. Can **NOT** be used with any other switch
/s<br /> /silent|-|Does not display the GUI but still runs checks and returns an Exit Code. Exit Code can be obtained using:<br />`(Start-Process WhyNotWin11.exe -PassThru -Wait).ExitCode`
/u<br /> /update|* buildtype (optional)|Downloads the latest of a specified build:<br />* Release: Default if no buildtype is specified<br />* Dev: Latest version automatically compiled based on github commits.