# claude-project-viewer

Visualizador **só leitura** das pastas de um projeto do Claude. Mostra a estrutura de pastas à esquerda e o código à direita, com realce de sintaxe e números de linha. Abre dentro do Claude, na web e no app de celular.

Foi feito para acompanhar o que o Claude Code está construindo sem sair do Claude: o Claude escreve e altera o código, e esta página serve para "abrir o capô" e olhar.

## Como funciona

- É uma página única (`index.html`) publicada como **artifact** do claude.ai.
- Ela lê os arquivos com a capability `files` do runtime de artifacts, que dá acesso às pastas de **um** projeto do Claude, com a permissão de quem está vendo.
- Essa permissão não está no HTML: é uma declaração feita no artifact depois de publicar:

```json
{ "files": { "project": "chan_<id do projeto>" } }
```

## Recriar em outro projeto

Com a skill `visualizador-codigo-projeto` instalada (cópia em `skill/SKILL.md`), peça ao Claude dentro do projeto: "cria o visualizador aqui". A skill:

1. pega o `index.html` deste repositório;
2. publica como artifact novo;
3. declara `files` com o id do projeto atual.

Na primeira abertura, toque em **Abrir as pastas** e libere a leitura.

## Limites

- Só lê as pastas do projeto do Claude. Não lê o GitHub direto: páginas de artifact não podem acessar sites externos.
- Só funciona como artifact dentro do Claude. Aberto direto no navegador (ou no GitHub Pages), a página aparece, mas não lê nada.
- Cada projeto precisa da sua cópia, porque a declaração aponta para um único projeto.
- Arquivos acima de 2 MB mostram só o começo. Notebooks `.ipynb` aparecem como o código das células, sem as saídas.
- Arquivos recém-salvos podem levar alguns segundos para aparecer.

## Por que não um mod ou plugin do Claude Code

Painéis de mod só aparecem no Claude Code do terminal, no app Desktop e na extensão do VS Code. Não aparecem no Claude Code web nem no celular ([documentação](https://code.claude.com/docs/en/mods.md)).

## Licença

MIT. Veja `LICENSE`.
