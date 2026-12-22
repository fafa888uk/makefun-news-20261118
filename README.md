# World news · 18 November 2026

A single front page for the [make.fun news image competition](https://make.fun/bounty/news-image-20261118). The layout is fixed to the date of the brief; it is not a live news feed.

[![News front page for 18 November 2026](entry.png)](entry.png)

## Export the page

The finished artwork is [entry.png](entry.png). [main.py](main.py) copies it to the output directory without resizing or re-encoding it. The script uses only the Python standard library.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

On Windows with PowerShell:

```powershell
$env:MAKEFUN_OUTPUT_DIR = "out"
python main.py
```

The output is `out/entry.png`. To view the original, open the image above.

[Competition brief](https://make.fun/bounty/news-image-20261118) · [License](LICENSE)
