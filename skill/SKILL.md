---
name: visualizador-codigo-projeto
description: Criar no projeto atual o Visualizador de código (artifact só leitura com árvore de pastas e código das pastas do projeto). Use quando Isaac pedir o visualizador em outro projeto.
---

# Visualizador de código no projeto atual

O visualizador é uma página (artifact do claude.ai) que lê as pastas do projeto com a capability `files` e mostra a árvore e o código, só leitura. Funciona na web e no celular dentro do Claude. A declaração `files` aponta para um único projeto, então cada projeto precisa da sua cópia.

## Passos

1. Descubra o id do projeto atual (`chan_...`). Ele aparece no contexto da sessão, em "Where you are". Se não houver projeto, avise que o visualizador só funciona dentro de um projeto do Claude Code e pare.
2. Pegue o HTML-fonte, nesta ordem:
   - `index.html` do repositório `zaccmarc/claude-project-viewer`, branch `main` (por exemplo `gh api repos/zaccmarc/claude-project-viewer/contents/index.html -H "Accept: application/vnd.github.raw"`);
   - se não der, o artifact original com `read_artifact`, slug `6367df25-85d8-4b0c-9caf-7facb6f1c8d2` (título "Visualizador de código").
3. Salve o HTML num arquivo local e publique como artifact novo com `publish_files` (título "Visualizador de código", ícone `code`). Não altere o código.
4. Declare a capability com `declare_capabilities`: `{"files": {"project": "<id do projeto atual>"}}`, usando a versão que o publish devolveu.
5. Entregue o link e diga em uma linha: na primeira vez, tocar em "Abrir as pastas" e liberar a leitura.

## Lembretes

- O visualizador só mostra o que está nas pastas do projeto (`/mnt/project-files/`). Para ver um repositório, o código precisa ser copiado para lá (por exemplo `projetos/<repo>/`) a cada passo.
- Páginas do Claude não acessam o GitHub direto: não tente trocar a leitura por chamadas à API do GitHub.
- Fale em português do Brasil.
