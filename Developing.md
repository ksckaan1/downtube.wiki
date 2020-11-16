For developing this app, firstly you need to have some Go packages. This packages exists in bellow:
1. "github.com/rakyll/statik/fs" for embed server files (like html, js, css...)
2. "github.com/webview/webview" for gtk based browser window
3. "gopkg.in/ini.v1" for writing and reading ini files
4. "github.com/sqweek/dialog" for file/folder dialog

After edit content of in public folder, you have to run `make run` command on terminal to see the difference.

You can review content of makefile.

# Others frameworks i used
- jQuery