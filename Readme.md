# Copilot instructions files

These files are intended to work on Windows, macOS, Linux machines equally well with GitHub Copilot for scientific computing development.

## Usage

```sh
git clone https://github.com/scivision/dotfiles

mkdir $HOME/.copilot
```

macOS / Linux:

```sh
ln -sfn $(pwd)/dotfiles/.copilot $HOME/.copilot
```

Windows PowerShell:

```powershell
New-Item -ItemType SymbolicLink -Path $HOME/.copilot -Target (Get-Location)/dotfiles/.copilot
```
