There are files generated in a folder every day and this file need to be consolidated to one single file then we can use the below to merge file in to one

Get-Content .\*\*.* | Set-Content newfile.file