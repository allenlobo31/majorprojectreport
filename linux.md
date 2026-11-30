# Compile the report on Linux

The provided `compile.bat`, `compile.ps1`, and bundled `.bin/tectonic.exe` are for Windows. On Linux, compile the report with XeLaTeX instead.

## 1. Install the required packages

On Ubuntu or a Debian-based distribution, run:

```bash
sudo apt update
sudo apt install texlive-xetex texlive-latex-extra texlive-publishers \
  texlive-science ttf-mscorefonts-installer
```

The Microsoft core fonts installer displays a license prompt. Confirm the prompt and accept the license to complete installation. The TeX packages require several hundred megabytes of disk space.

## 2. Build the report

From the repository directory (the directory containing `main.tex`), run:

```bash
set -e
xelatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
cp main.pdf final_report.pdf
```

The repeated XeLaTeX passes resolve references and the bibliography. `set -e` stops the commands if a build step fails, preventing a failed build from being copied as the final report.

## 3. Open the PDF

```bash
xdg-open final_report.pdf
```

The build creates LaTeX auxiliary files such as `.aux`, `.log`, and `.toc`; these are ignored by Git. The generated `main.pdf` and `final_report.pdf` are not ignored.
