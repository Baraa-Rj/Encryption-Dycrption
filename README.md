# Caesar Cipher

**Encode and decode messages by shifting every letter,** in a small window made with Python and Tkinter.

![Python 3](https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/UI-Tkinter-2ea44f)

<img src="docs/screenshot.png" width="420" alt="The text 'meet me at the gate' encoded with a shift of 5 as 'rjjy rj fy ymj lfyj'">

```bash
git clone https://github.com/Baraa-Rj/Encryption-Dycrption
cd Encryption-Dycrption
python3 main.py
```

Choose **Encode** or **Decode**, type your text and a shift, then press **Process**. With a shift of 5, `a` becomes `f`, and `z` wraps around to `e`. Spaces and punctuation stay as they are, and capitals become small letters.

This is a two-thousand-year-old puzzle, not protection. There are only 25 shifts to try, so never use it for real secrets.

There is nothing to install apart from Python. On Ubuntu and Debian, Tkinter is a separate package: `sudo apt install python3-tk`.
