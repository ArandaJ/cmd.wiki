 - Delete files older than #days
> change variable `-d 365` to you desired amount of days 
```cmd
forfiles -p "C:\Users\username" -s -m *.* -d -365 -c "cmd /c echo @file"
```