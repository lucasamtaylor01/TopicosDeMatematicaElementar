# Compilar LaTeX no VS Code

1. Abra a pasta da resolução no VS Code.
2. Abra **Terminal > Novo Terminal** e navegue até a pasta do arquivo `.tex`.
3. Para compilar `ex01.tex`, execute:

   ```bash
   latexmk -pdf -jobname=solution_ex01 -auxdir=latex-files-ex01 -outdir=. ex01.tex
   ```

O PDF `solution_ex01.pdf` ficará na pasta atual; os arquivos auxiliares ficarão
em `latex-files-ex01/`. Abra o PDF para visualizar a resolução.

Para outro exercício, altere `ex01` nas três partes do comando. Por exemplo:

```bash
latexmk -pdf -jobname=solution_ex02 -auxdir=latex-files-ex02 -outdir=. ex02.tex
```
