Group Policy Key: `HKLM\Software\Policies\Robert Maehl Software\WhyNotWin11`

## General Values

Value|Type|Description
----|----|----
ForcedMUI|DWORD|Force [MUI Language](https://www.autoitscript.com/autoit3/docs/appendix/OSLangCodes.htm)
NoAppName|DWORD|Hide Sidebar Program Name
NoInfoBox|DWORD|Hide ( i ) Hover Icons and Descriptions
NoPopUp|DWORD|Hide Results Summary PopUp (Not the Main Window)
NoProgress|DWORD|Hide Startup Progress Bar
NoSettings|DWORD|Hides Various Parts of the Settings Menu depending on Value (Add Values Together)<br /> * 1: Hide Info Pane<br /> * 2: Hide Guides Pane<br /> * 4: Disable Translation Switcher<br /> * 8: Hide Translation Metadata Info<br /> * 16: Disable Theme Switcher<br /> * 32: Hide Theme Metadata Info<br /> * 65535: Hide All Settings
NoSocials|DWORD|Hide Upper Sidebar Icons
NoUpdate|DWORD|Hide Update Button

## Theming

Value|Type|Description
----|----|----
FooterImg|STRING|Change Displayed Footer Image to PNG, takes Priority over ThemeFile
MainImg|STRING|Change Displayed Background Image to PNG, takes Priority over ThemeFile
SetAppName|STRING|Change Displayed Sidebar Program Name
SideBarImg|STRING|Change Displayed Sidebar Image to PNG, takes Priority over ThemeFile
ThemeFile|STRING|Full File Path to Theme Template File