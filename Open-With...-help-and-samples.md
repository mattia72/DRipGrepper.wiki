## File Path and Location Placeholders:
* `<DIR>` : Directory (search path)
* `<FILE>` : File path
* `<ROW>` : Line number
* `<COL>` : Column number

## Example Program Parameters:
* explorer.exe `/select,"<FILE>"`
* notepad.exe `"<FILE>"`
* code.exe `--reuse-window "<DIR>" --goto "<FILE>:<ROW>:<COL>"`
* notepad++.exe `"<FILE>" -n<ROW> -c<COL>`
* nvim-qt.exe `-c "+normal <LINE>G<COL>l" -- "<FILE>"`

