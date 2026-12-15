# DEV.LOVE — Estrutura de Arquivos

Aplicativo web interativo (PWA) configurado com `logo.png` na tela de carregamento e `logo39.png` como ícone do aplicativo.

## Arquivos na raiz do projeto

- `index.html` — aplicativo principal com `logo.png` na tela de carregamento e `logo39.png` nos ícones (`icon` e `apple-touch-icon`).
- `manifest.json` — manifesto do PWA apontando para `./logo99.png` como ícone do aplicativo (`background_color` e `theme_color` em `#1a0d12`).
- `service-worker.js` — cache offline (`dev-love-v7`) incluindo `index.html`, `logo.png`, `logo39.png` e `./manifest.json`.
- `logo.png` — imagem exibida na tela de carregamento.
- `logo39.png` — ícone do aplicativo (PWA / tela inicial / aba).
- `.gitignore` — regras de arquivos ignorados pelo Git.
- `README.md` — instruções de organização e publicação.

## Como colocar no GitHub

1. Coloque todos os arquivos acima (`index.html`, `manifest.json`, `service-worker.js`, `logo.png`, `logo99.png`, `.gitignore`, `README.md`) na raiz do repositório.
2. Envie os arquivos para o repositório no GitHub.
3. Ative o GitHub Pages em `Settings > Pages` (branch principal e pasta `/ (root)`).
4. ..
