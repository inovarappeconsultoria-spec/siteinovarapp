# inovarAPP — Site Institucional

Site institucional estático da **inovarAPP** (HTML, CSS e JavaScript puros, sem build).
Pronto para hospedar no **GitHub Pages** ou em qualquer hospedagem estática.

## Estrutura

```
inovarapp-site/
├── index.html              # página completa (HTML + CSS + JS)
├── assets/
│   └── logo-inovarapp.jpg  # logomarca (cabeçalho, rodapé, favicon e Open Graph)
└── README.md
```

## Publicar no GitHub Pages (4 passos)

1. Crie um repositório no GitHub (ex.: `inovarapp-site`) e envie os arquivos
   desta pasta para a branch `main` (o `index.html` precisa ficar na raiz).
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`
   e pasta `/ (root)`. Salve.
4. Aguarde alguns minutos: o site entra no ar em
   `https://SEU-USUARIO.github.io/inovarapp-site/`.

> Dica: se o repositório se chamar `SEU-USUARIO.github.io`, o site abre
> direto em `https://SEU-USUARIO.github.io/`.

## Domínio próprio (ex.: www.innovarapp.com.br)

1. Em **Settings → Pages → Custom domain**, informe o domínio e salve
   (o GitHub cria um arquivo `CNAME` no repositório).
2. No painel DNS do domínio, crie:
   - Registro **CNAME** de `www` para `SEU-USUARIO.github.io`
   - Para o domínio raiz (`innovarapp.com.br`), registros **A** para os IPs
     do GitHub Pages: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153` e `185.199.111.153`.
3. Volte em **Settings → Pages** e marque **Enforce HTTPS** quando o
   certificado estiver pronto (pode levar alguns minutos/horas).

## Como atualizar os links de download

Os aplicativos gratuitos ficam no array `FREE_APPS`, dentro do
`<script>` no final do `index.html`. Para trocar o link de um app,
edite apenas o campo `link` dele (aceita `.apk`, `.exe` ou endereço web):

```js
const FREE_APPS = [
  {
    name: "SOS Segurança",
    // ...
    link: "https://SEU-LINK-REAL/SOS-Seguranca.apk", // <-- troque aqui
  },
  // ...
];
```

Para adicionar um novo app, copie um bloco inteiro e ajuste nome,
categoria, plataforma (`Android`, `Desktop` ou `Web`), versão, tamanho,
descrição e instruções de instalação. Os filtros e a busca passam a
incluí-lo automaticamente.

## Contato configurado no site

- WhatsApp: (84) 99189-0228 — https://wa.me/5584991890228
- E-mail: contato@innovarapp.com.br

© 2026 inovarAPP - Todos os direitos reservados.
