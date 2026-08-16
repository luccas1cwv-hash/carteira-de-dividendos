# Carteira de Dividendos

Dashboard pessoal para acompanhar fundos de investimento (FIIs), cotas e dividendos, com busca automática de cotações via [brapi.dev](https://brapi.dev).

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser privado).
2. Suba o arquivo `index.html` deste pacote para a raiz do repositório.
3. Vá em **Settings → Pages**.
4. Em "Build and deployment", selecione **Deploy from a branch**.
5. Em "Branch", selecione `main` e a pasta `/ (root)`. Salve.
6. Em alguns minutos o GitHub mostra o link, algo como:
   `https://SEU_USUARIO.github.io/NOME_DO_REPO/`

## Token da API

O token da brapi.dev já está embutido no arquivo (campo padrão). Para trocar,
use o ícone de engrenagem (⚙) dentro do próprio dashboard — ele salva o novo
token no armazenamento do navegador, sem precisar editar o código.

**Atenção:** como o repositório fica público (a não ser que você marque como
privado), qualquer pessoa com o link do site consegue ver o token no código-fonte.
Isso é aceitável para o plano gratuito da brapi.dev, mas evite deixar em um
repositório público se um dia migrar para um plano pago.

## Dados salvos

A carteira (fundos, cotas, preços, dividendos) fica salva no armazenamento local
do navegador de cada dispositivo — não é compartilhada entre computadores/celulares
diferentes a não ser que você acesse pelo mesmo navegador.
