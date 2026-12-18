# Copilot instructions files

These files are intended to work on Windows, macOS, Linux machines equally well with GitHub Copilot for scientific computing development.

## Usage

```sh
git clone https://github.com/scivision/dotfiles

mkdir $HOME/.copilot
```

macOS / Linux:

```sh
ln -sfn $(pwd)/dotfiles/.copilot/copilot-instructions.md $HOME/.copilot/copilot-instructions.md
ln -sfn $(pwd)/dotfiles/.copilot/instructions/ $HOME/.copilot/instructions/
```

Windows PowerShell:

```powershell
New-Item -ItemType SymbolicLink -Path $HOME/.copilot/copilot-instructions.md -Target (Join-Path (Get-Location) 'dotfiles/.copilot/copilot-instructions.md')

New-Item -ItemType SymbolicLink -Path $HOME/.copilot/instructions -Target (Join-Path (Get-Location) 'dotfiles/.copilot/instructions')
```
