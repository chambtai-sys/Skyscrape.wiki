# Getting Started

## Python (3.10+)

```bash
git clone https://github.com/chambtai-sys/Skyscrape.git
cd Skyscrape
python -m skyscrape --version     # skyscrape 2.0.0
python -m skyscrape --logo
python -m skyscrape view examples/colemak.sky
python -m skyscrape analyze examples/colemak.sky --text "hello world"
python -m skyscrape compare examples/qwerty.sky examples/colemak.sky
python -m skyscrape compile examples/colemak.sky --to ahk --out colemak.ahk
```

No installation or dependencies are required. Optionally:
`pip install .` provides the `skyscrape` console script.

## PowerShell 7

See [[PowerShell]].

## Next

- [[Layout Format]] — write your own `.sky` file
- [[FAQ]]