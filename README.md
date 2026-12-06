![screenshot](docs/screenshot.png)
## Hackatime dashboard that runs in the terminal. Written in bash.

```bash
# Download and run
$ chmod +x ./hackattyme
# to view leaderboards
$ ./hackattyme
# to view a user's general stats
$ ./hackattyme [username]
# to view project specific stats
$ ./hackattyme [username] [project name]

# Run without download
$ bash <(curl -fsSL https://raw.githubusercontent.com/Ancoder2009/hackattyme/refs/heads/main/hackattyme)
$ bash <(curl -fsSL https://raw.githubusercontent.com/Ancoder2009/hackattyme/refs/heads/main/hackattyme) [username]
$ bash <(curl -fsSL https://raw.githubusercontent.com/Ancoder2009/hackattyme/refs/heads/main/hackattyme) [username] [project name]
```

Username must exist and hackatime profile set public.
Terminal must be fullscreened or the script will have errors.

# Theming
![leaderboards blue theme](docs/theme.png)

Theming can be done by creating a file at ~/.hackattyme_theme.
The contents of the file should have the following:
```
[Primary] [Secondary] [Gradient Banner 1-6]
```
The colors should be in ansi color code.

# Theming Examples
Default (orange) theme:
```
202 220 202 208 214 220 227 220
```
Light blue theme (shown in the screenshot above):
```
39 33 27 33 39 45 51 45
```