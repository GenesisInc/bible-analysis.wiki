One day when I wanted to demo `task trips` to a friend I got below error and I couldn't figure out what was causing it. 

Error message:

```bash
❯ task trips
task: [trips] uv run main.py trips

dyld[48497]: Library not loaded: /opt/homebrew/Cellar/python@3.12/3.12.7_1/Frameworks/Python.framework/Versions/3.12/Python
  Referenced from: <10DC4C2C-6DE4-35FC-8802-14F113EF8C6B> /Users/rt/orgs/robert.net/git/github.com/genesisinc/bible-analysis/.venv/bin/python3
  Reason: tried: 
 '/opt/homebrew/Cellar/python@3.12/3.12.7_1/Frameworks/Python.framework/Versions/3.12/Python' (no such file),
 '/System/Volumes/Preboot/Cryptexes/OS/opt/homebrew/Cellar/python@3.12/3.12.7_1/Frameworks/Python.framework/Versions/3.12/Python' (no such file), 
 '/opt/homebrew/Cellar/python@3.12/3.12.7_1/Frameworks/Python.framework/Versions/3.12/Python' (no such file)
task: Failed to run task "trips": exit status 1

```
Fix:
- deleted local .venv folder and created with task.

```bash
❯ rm -rf .venv


❯ task uv-sync
task: [uv-sync] uv sync
uv run python3 -m spacy download en_core_web_sm

Using CPython 3.12.8 interpreter at: /opt/homebrew/opt/python@3.12/bin/python3.12
Creating virtual environment at: .venv
Resolved 65 packages in 0.45ms
Installed 63 packages in 185ms
 + annotated-types==0.7.0
 ...
 + weasel==0.4.1
 + wrapt==1.16.0
 + xyzservices==2024.9.0
Collecting en-core-web-sm==3.8.0
  Downloading https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl (12.8 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 12.8/12.8 MB 17.8 MB/s eta 0:00:00
Installing collected packages: en-core-web-sm
Successfully installed en-core-web-sm-3.8.0
✔ Download and installation successful
You can now load the package via spacy.load('en_core_web_sm')

```

verification:

```bash
❯ task trips
task: [trips] uv run main.py trips

generated trips map with 15 points
```