Create repository with username.github.io
Set up gh-pages on github
create file quarto-publish.yml
copy _quarto.yml, gitignore, CNAME, index.qmd Styles.css

## Run locally

Install Quarto:

```powershell
winget install --id Posit.Quarto --exact --source winget --accept-source-agreements --accept-package-agreements
```

Then open the Command Palette in VS Code and run one of:

- `Tasks: Run Task` -> `Quarto: Preview`
- `Tasks: Run Task` -> `Quarto: Render`
