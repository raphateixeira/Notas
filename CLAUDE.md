# CLAUDE.md

Contexto para sessões futuras do Claude Code neste repositório.

## O que é este repositório

`Notas` é um satélite do hub acadêmico do Prof. Dr. Raphael Teixeira
(`raphateixeira.github.io`, UFPA-CAMTUC-FEE), publicado em
<https://raphateixeira.github.io/Notas/>, linkado a partir da aba **Notas** da barra de
navegação principal. Formato canônico: Quarto (`quarto render`, `execute.freeze: auto`).
Tema visual: `TemaRTx.scss` (idêntico ao usado por TikZ, Manim, DeepLearning,
MetodosNumericos, ControleEstados, DataDrivenControl — não inventar paleta própria).

O conteúdo principal são os **Livros** (`leituras/<livro>/`, uma pasta por livro, com slides e
notas complementares). A pasta pública dos livros chama-se
`leituras/` (e não `livros/`) porque `Livros/` guarda os PDFs locais e, no macOS, os dois
nomes colidiriam.

## REGRA INEGOCIÁVEL: nunca versionar PDFs/ebooks

Este repositório é **público** (o GitHub Pages exige, no plano gratuito). O usuário não quer
os PDFs dos livros no GitHub, em hipótese alguma (direitos autorais). As figuras usadas nos
slides podem ser versionadas; o PDF do livro não.

- Os PDFs ficam só localmente em `Livros/` (no `.gitignore`, junto com `*.pdf`, `*.epub`,
  `*.djvu`).
- Existe um hook local `.git/hooks/pre-commit` que barra qualquer PDF/ebook no commit. Ele
  não é versionado: em um clone novo, recrie-o (bloquear
  `git diff --cached --name-only` com `\.(pdf|epub|djvu)$`).
- **Nunca** use `git add -f` em PDF, nem `git add -A` sem conferir `git status` antes.
  Não ignore o hook (`--no-verify`).

## Livros: pasta, não repositório

Cada livro é uma **pasta** deste repositório, nunca um repositório Git separado. Decisão de
2026-09-23 (reverte a de 2026-08-23, que criara um repositório privado `Livro*` por livro;
esses repositórios foram excluídos). Motivo: repositório privado não publica GitHub Pages
no plano gratuito, e o único motivo real para privacidade eram os PDFs, que agora ficam
fora do repositório.

Cada pasta (`<autor>-<assunto>/`, kebab-case) contém:

- `index.qmd` — página do livro (título, autor, edição, lista de capítulos com links para os
  decks na mesma pasta; sem bloco `format:` — herda o tema do projeto).
- um `.qmd` **revealjs** por capítulo/aula, com o front matter dos decks existentes (tema
  `[simple, ../TemaRTx.scss]`, logo `../imgs/ufpa-colorido.png`, 1600x900, transição
  `fade`). Modelo completo: `leituras/chan-probabilidade/Cap01MathBack.qmd`.
- `imgs/` (opcional) — figuras do livro usadas nos slides (referenciadas como `imgs/…`).

Convenção das notas (decks) de cada livro:

- `title:` = título da nota (nome da seção, em português); `subtitle:` = `"<seções> - <Autor>:
  <Título curto>"`, p.ex. `"1.1 - Brunton: Optimization"` ou `"3.3–3.4 - Chan: Probability for
  Data Science"`. Sem `footer:` (o rodapé "UFPA - NDAE - PPCA" foi removido).
- Sem slide de Sumário, sem slides de seção (`# Título`), sem "Resumo da aula" e sem
  slide de Referências (a nota é de um livro só). Se houver citação `[@chave]` no texto, use
  `suppress-bibliography: true` no front matter. O texto dos slides é justificado pelo tema.
- O `index.qmd` do livro lista as notas dos três primeiros capítulos, agrupadas por capítulo
  (`### Capítulo N — <título original>`), numeradas `Nota N — <seções> [Título](arquivo.qmd)`;
  as ainda não escritas aparecem sem link, com *(prevista)*. A divisão (uma nota por seção ou
  seções agrupadas) foi decidida pela extensão das seções no sumário do livro. Ao escrever uma
  nota prevista, crie o `.qmd` com o mesmo título e troque o item por um link.
- Não há `_roteiro.md` por livro (a convenção foi abandonada em 2026-09-28): não criar.
- Todo deck termina com `{{< include ../../_encerramento.qmd >}}`: slide de encerramento sem título
  (fundo cinza #E4E3E8, logo da UFPA, nome, UFPA e e-mail), com o estilo `.encerramento` do tema.
  Para mudar o encerramento de todos os decks, edite só `_encerramento.qmd` (raiz).
- O logo da UFPA na capa é desenhado pelo tema (`#title-slide::before`, imagem embutida); o
  `data-background-image` do `title-slide-attributes` é ignorado.

Livros atuais (em `leituras/`): `chan-probabilidade`, `brunton-otimizacao`, `brunton-kutz-data-driven`,
`bishop-deep-learning`, `strang-linear-algebra`, `ventura-geometria-diferencial`,
`larson-calculo-multivariavel`, `hasan-advanced-control-power-converters`,
`landau-zito-digital-control`, `ljung-system-identification`,
`markovsky-low-rank-approximation`, `pillonetto-regularized-system-identification`,
`waarde-data-based-linear-systems`.

Ao adicionar um livro novo: criar a pasta e o `index.qmd`; adicionar a entrada em
`referencias.bib`; adicionar o item no menu **Livros** de `_quarto.yml` e a linha na tabela
de `index.qmd`. Escreva apenas o que foi de fato lido — nunca invente numeração de
teorema, equação ou resumo de capítulo.

Notas conceituais de Deep Learning ficam aqui (`bishop-deep-learning/`); implementações de
código substanciais vão para o satélite
[DeepLearning](https://raphateixeira.github.io/Ensino/#aprendizagem-maquina).

## Fundamentos: fora do Notas (desde 2026-12-09)

Não existe mais `fundamentos/`. Cada tema de estudo tem repositório público próprio, com site:
`IdentificacaoSistemas`, `ControleDigital`, `ControleMPC`, `RespostaFrequencia` e `ConversoresEnergia`
(decks em `Notas/`, página na raiz). O panorama de controle baseado em dados (`CBD01`, `CBD02`) foi
apagado: o índice dos métodos é a seção `#controle-dados` do `index.qmd`. O `404.qmd` redireciona os
endereços antigos `fundamentos/<tema>/...`.

Tema novo de estudo = repositório novo, não pasta aqui. Notas de leitura de livros continuam aqui e são as
fontes dos temas (os repositórios dos temas linkam `https://raphateixeira.github.io/Notas/leituras/...`).
