# Alterações — correção de licença (28/12/2026)

- Criado o arquivo `LICENSE` (MIT, Guilherme Meloni). O README já anunciava MIT e linkava `./LICENSE`, mas o arquivo não existia.
- Os créditos a fzf e Catppuccin no README já estavam certos e não foram mexidos.

# Alterações — correção do clone e do menu (28/12/2026)

- README: o comando de instalação estava `git clone [https://...](https://...)` (link Markdown dentro do bloco de código) e o clone falhava com `protocol '[https' is not supported`. Agora é a URL pura.
- Script: menu em ordem fixa (`MENU_ORDER`) em vez da ordem aleatória do array associativo; `options` inicializada (seguro com `set -u` em bash antigo); `clear` não cospe erro quando `TERM` está vazio/inválido.
- Testado: `bash -n`, shellcheck, seleção de categoria e saída com fzf simulado e fzf real (`--filter`).
