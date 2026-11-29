# Portal Respawn

Trabalho final de **IAW – IFPI** (Projeto 6: Portal de games), feito somente com HTML e CSS.

**Aluno(a):** Pedro Gabriel Sales da Silva
**Site publicado:** https://pg2603.github.io/trabalho-final-Desenvolvimento-de-um-site-com-HTML-e-CSS/

## Descrição do site

O Portal Respawn é um guia de jogos eletrônicos com fichas de oito jogos de gêneros diferentes
(Minecraft, Celeste, The Witcher 3, Hades, Stardew Valley, Hollow Knight, Counter-Strike 2 e Rocket League),
rankings, comparativos de plataformas, requisitos e glossário de termos.

## Páginas desenvolvidas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Apresentação do portal, jogos em destaque e dicas de escolha |
| `jogos.html` | Catálogo por plataforma e gênero e fichas de 8 jogos |
| `rankings.html` | Ranking em contagem regressiva, tabela de notas, linha do tempo e listas por critério |
| `comparativos.html` | Tabela de plataformas e tabela de requisitos mínimos e recomendados |
| `sobre.html` | Sobre o projeto, glossário (FPS, RPG, DLC, NPC...) e referências |

## Organização dos arquivos

```
trabalho-final-html-css/
  index.html  jogos.html  rankings.html  comparativos.html  sobre.html
  estilos.css                 (tema principal, ativo no site publicado)
  estilos-alternativos.css    (tema alternativo, somente no repositório)
  README.md
  imagens/
```

### Dois temas visuais

As páginas usam `estilos.css`. Para ver o tema alternativo (claro), troque no `<head>` de qualquer página
`href="estilos.css"` por `href="estilos-alternativos.css"`. O HTML não muda: as duas folhas têm os mesmos seletores,
só mudam cores, fontes e alinhamentos.

## Ferramentas de inteligência artificial utilizadas

- Claude (Anthropic)

### Situações em que a IA ajudou

1. **Planejamento:** organizou as cinco páginas, o conteúdo de cada uma e a forma de cumprir cada item do checklist do trabalho.
2. **Código:** gerou o HTML e o CSS das páginas, incluindo as tabelas com `colspan` e `rowspan`, as listas aninhadas e os links entre seções de páginas diferentes.
3. **Imagens:** criou as ilustrações originais, o favicon e as texturas de fundo por meio de um script, sem usar capas oficiais.
4. **Testes:** conferiu se todos os links, âncoras, imagens e textos `alt` existem e funcionam.

### Situação em que o aluno corrigiu ou adaptou uma sugestão da IA

- A IA gerou o site usando tags HTML como header, main, section, article, footer e dl, que não foram vistas na disciplina. Como o trabalho pede para usar apenas o conteúdo estudado, pedi para substituí-las por div com id e class, e o CSS foi ajustado para os novos seletores. Além de mais algumas tags que eu conhecia que pedir para IA acrescentar para ver se ira ficar bom.
## Referências

- Textos: autoria do portal, com apoio de IA, revisados pelo aluno. Informações conferidas nos sites oficiais.
- Imagens: ilustrações originais geradas por código; não são capas ou artes oficiais dos jogos.
- Sites oficiais consultados:
  - https://www.minecraft.net/
  - https://www.celestegame.com/
  - https://www.thewitcher.com/
  - https://www.supergiantgames.com/games/hades/
  - https://www.stardewvalley.net/
  - https://www.hollowknight.com/
  - https://www.counter-strike.net/
  - https://www.rocketleague.com/
- Fontes: Bungee e Nunito (tema principal), Pixelify Sans e Lato (tema alternativo), todas do Google Fonts.

## Observações

- Os requisitos de hardware são **valores aproximados**; confira nas páginas oficiais.
- As notas dos jogos são editoriais, do próprio portal.
