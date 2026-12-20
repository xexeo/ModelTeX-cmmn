![ModelTeX-cmmn](logo.svg)

# ModelTeX-cmmn

Pacote planejado da família [ModelTeX](https://github.com/xexeo/ModelTeX) para diagramas em LaTeX/TikZ.

**Estado:** em desenvolvimento.
**Norma de referência:** [CMMN 1.1](https://www.omg.org/spec/CMMN/1.1).

## Primeiro incremento

Casos, estágios, tarefas, marcos, eventos, sentries e arquivos de caso.

Exemplo de aceitação: Um caso de atendimento com etapas discricionárias, um marco e critérios de entrada e saída.

O pacote requer [ModelTeX-base](https://github.com/xexeo/ModelTeX-base) 0.6.5 ou posterior. O [manual](docs/manual.pdf) delimita a cobertura, descreve a API e contém os exemplos compilados.

## Compilação e verificação

```sh
latex modeltex-cmmn.ins
pdflatex -halt-on-error modeltex-cmmn-tests.tex
lualatex -halt-on-error modeltex-cmmn-tests.tex
pdflatex -halt-on-error modeltex-cmmn.dtx
lualatex -halt-on-error modeltex-cmmn.dtx
```

[Página do projeto](https://xexeo.github.io/ModelTeX-cmmn/) · [Português](https://xexeo.github.io/ModelTeX-cmmn/pt/)

Licença LPPL 1.3c ou posterior.