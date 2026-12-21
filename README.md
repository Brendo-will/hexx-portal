# Portal [HEXX]GODSLAYERS — Reino #109

Guia estático responsivo para novos jogadores da aliança: página de boas-vindas com checklist da primeira semana, ranks e regras do clã, guias de jogo, calendário do Duelo da Aliança (VS) e FAQ pesquisável.

## Como publicar no GitHub Pages
1. Suba `index.html`, `updates.json`, `logo-hexx.jpg` e `README.md` na raiz do repositório.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment / Branch**, selecione `main` e pasta `/ (root)`.
4. Clique em **Save**.

## Atualização semanal
Edite apenas o arquivo `updates.json` para atualizar avisos, dicas e perguntas do FAQ sem alterar o HTML. As perguntas do JSON complementam o FAQ base; perguntas com o mesmo texto substituem as respostas originais. O calendário base pode ser substituído com a chave opcional `calendario`. A chave `conselho` (lista de `{ "nome": "...", "cargo": "..." }`) mostra os líderes na aba Nosso Clã; se ficar vazia, o cartão não aparece.

## Teste local
Execute `python3 -m http.server 8000` na pasta do projeto e acesse http://localhost:8000 para testar o carregamento do JSON.
