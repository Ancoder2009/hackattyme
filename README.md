![screenshot](docs/screenshot.png)
Hackatime dashboard that runs in the terminal. Written in bash.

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