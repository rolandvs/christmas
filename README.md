# Collection of Christmas fun

# sl-xmas

In style of `sl`, the `ls` equivalent you get a nice Christmas greeting. 

![xmas](/xmas.png)



```
Usage: sl-xmas [-l] [-t] [-a] [-F] [-n] [-e] [anything else is ignored, like sl]
  (default)  Rudolph + reindeer pulling Santa's sleigh
  -l / -t    Rudolph pulling a decorated Christmas tree on a sled
  -a         Santa shouts "HO HO HO!" and drops presents
  -F         the sleigh takes off and flies up across the screen
  -n         no snow
  -q         quiet: no "Merry X-mas and a Happy New Year" ticker on top
  -e         allow Ctrl+C to quit (like sl -e; otherwise Ctrl+C is ignored)
Flags combine just like sl:  sl -la  ->  tree + presents

```

To make it run on Linux or OSX:
```
chmod +x sl-xmas
```

Optionally make it `sl`

```
mkdir -p ~/.local/bin && mv sl-xmas ~/.local/bin/sl
# ~/.local/bin must be in your PATH
```

On Windows, Python's built-in curses isn't available, so you'd need to run `pip install windows-curses` first, or use WSL.


