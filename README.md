Projeto QR Code

Aplicacao de terminal desenvolvida em Node.js para gerar QR Codes e senhas aleatorias diretamente no console.

Funcionalidades
Geracao de QR Code a partir de links.
Geracao automatica de senhas aleatorias.
Configuracao de tamanho e caracteres da senha via .env.
Tecnologias utilizadas
Node.js
prompt
qrcode-terminal
chalk
crypto
Instalacao

Instale as dependencias:

npm install

Crie um arquivo .env:

UPPERCASE_LETTERS=false
LOWERCASE_LETTERS=false
NUMBERS=true
SPECIAL_CHARACTERS=true
PASSWORD_LENGTH=12
Execucao
npm start

O sistema exibira:

1 - QRCODE
2 - PASSWORD
1: gera um QR Code no terminal.
2: gera uma senha aleatoria.
Estrutura
src/
  index.js
  prompts-schema/
  services/
    password/
    qr-code/
Observacoes
