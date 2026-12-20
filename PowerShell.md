# PowerShell Edition

In Skyscrape 2.0 the former **Skyscrape-for-PowerShell** repository was
merged into this repository under `powershell/`. That repository now only
redirects here.

```powershell
Import-Module ./powershell/Skyscrape.psd1
Show-SkyscrapeLogo
Get-SkyscrapeVersion
./powershell/Skyscrape.ps1 view examples/colemak.sky
./powershell/Skyscrape.ps1 analyze examples/colemak.sky -Text 'hello world'
./powershell/Skyscrape.ps1 compare examples/qwerty.sky examples/colemak.sky
./powershell/Skyscrape.ps1 compile examples/colemak.sky -To ahk -Out colemak.ahk
```

## Functions

- `Import-SkyscrapeLayout`, `Export-SkyscrapeLayout`
- `Show-SkyscrapeLayout`, `Show-SkyscrapeLogo`
- `Measure-SkyscrapeLayout`, `Compare-SkyscrapeLayout`
- `ConvertTo-SkyscrapeAhk`, `Get-SkyscrapeVersion`, `Get-SkyscrapePreset`

## Tests

```powershell
pwsh -File powershell/Tests.ps1
```

Requires PowerShell 7 (`pwsh`). The `.sky` format is shared with the
Python edition — see [[Layout Format]].