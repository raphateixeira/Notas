# Notas

Notas de leitura de livros-texto, publicadas em
<https://raphateixeira.github.io/Notas/>. Satélite do hub acadêmico
[raphateixeira.github.io](https://raphateixeira.github.io), linkado a partir da barra de
navegação principal (aba **Notas**).

- **Fundamentos**: desde 2026-12-09 cada tema tem repositório próprio — [Identificação de Sistemas](https://raphateixeira.github.io/IdentificacaoSistemas/) · [Controle Digital](https://raphateixeira.github.io/ControleDigital/) · [Controle Preditivo (MPC)](https://raphateixeira.github.io/ControleMPC/) · [Resposta em Frequência](https://raphateixeira.github.io/RespostaFrequencia/) · [Conversores de Energia](https://raphateixeira.github.io/ConversoresEnergia/).
- **Livros** (`leituras/`): notas de leitura em slides, **uma pasta por livro**; notas
  complementares sobre um tema do livro (ex.: MPC em `leituras/brunton-otimizacao/`) ficam
  na mesma pasta.

> **Este repositório é público. Nunca versione PDFs/ebooks dos livros** (direitos autorais).
> Eles ficam apenas localmente em `Livros/`, que está no `.gitignore` junto com `*.pdf`,
> `*.epub` e `*.djvu`. Veja [CLAUDE.md](CLAUDE.md).

## Estrutura

- `index.qmd` — cards de Livros (com capa), controle baseado em dados e coleções.
- `leituras/<autor>-<assunto>/` — um livro: `index.qmd` (página do livro) e um `.qmd` revealjs por
  capítulo/aula (`chan-probabilidade/`, `brunton-otimizacao/`, `brunton-kutz-data-driven/`,
  `bishop-deep-learning/`, `strang-linear-algebra/`, `ventura-geometria-diferencial/`,
  `larson-calculo-multivariavel/`, `hasan-advanced-control-power-converters/`,
  `landau-zito-digital-control/`, `ljung-system-identification/`, `markovsky-low-rank-approximation/`, `pillonetto-regularized-system-identification/`,
  `waarde-data-based-linear-systems/`).
- `imgs/` — logos da UFPA usados nos slides.
- `referencias.bib`, `abnt.csl` — bibliografia (uma entrada por livro) e estilo.
- `_templates/nota-modelo.qmd` — modelo de nota complementar de um livro (artigo HTML).

## Uso local

```bash
quarto render
quarto preview
```

Requer Quarto ≥ 1.9 e Python (ambiente conda/Miniforge com `requirements.txt` instalado).

## Publicação

`.github/workflows/publish.yml` renderiza e publica via GitHub Pages a cada push em
`main`, usando o workflow reutilizável `raphateixeira/.github`.
