# Donaliu — Coleção Clareia (Site Oficial)

Site estático pronto para publicação no **GitHub Pages** (gratuito), **Vercel** ou **Netlify**, com 59 fotos reais dos catálogos oficiais *Clareia* e *Moda Praia*, vídeos clicáveis do YouTube, blog da Shoulderbag, avaliações reais do Google e Sacola com cálculo automático de parcelamento e fechamento via WhatsApp `(81) 98737-7268`.

## Arquivos incluídos

- `index.html` — Site completo e autossuficiente (todas as imagens já embutidas; abre direto no navegador e funciona sem servidor).
- `robots.txt` — Instrução de indexação para o Google.
- `sitemap.xml` — Mapa do site para cadastrar no Google Search Console.
- `CNAME.example` — Modelo para configurar o domínio próprio no GitHub Pages (renomeie para `CNAME` quando comprar o domínio).

## 1. Como publicar no GitHub Pages (grátis) para mostrar para a Carol

1. Acesse https://github.com e crie um repositório novo (ex.: `donaliu-site`), marcando como **Public**.
2. Clique em **Add file > Upload files** e envie todos os arquivos desta pasta (`index.html`, `robots.txt`, `sitemap.xml`, `README.md`).
3. Clique em **Commit changes**.
4. Vá em **Settings > Pages**.
5. Em **Build and deployment > Source**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`, e clique em **Save**.
6. Em 1–2 minutos seu link ficará no ar em:
   `https://SEU-USUARIO.github.io/donaliu-site/`

## 2. Como conectar um domínio próprio (ex.: `donaliu.com.br`)

1. Registre o domínio no **Registro.br** (`donaliu.com.br`).
2. No repositório do GitHub, renomeie `CNAME.example` para `CNAME` (sem `.example`) com apenas o domínio dentro (`donaliu.com.br`).
3. No painel DNS do Registro.br, adicione:
   - 4 registros **A** apontando `@` para:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - 1 registro **CNAME** de `www` apontando para `SEU-USUARIO.github.io`
4. Em **Settings > Pages**, marque **Enforce HTTPS** assim que o certificado ficar ativo.

## 3. Como lançar e corrigir o link no Google

1. **Google Search Console**: cadastre o domínio e envie o `sitemap.xml`.
2. **Perfil da Empresa no Google (Google Meu Negócio)**: substitua o link quebrado da Nuvemshop (`.../admin/v2/dashboard`) pelo novo endereço do site (`https://donaliu.com.br`).
3. **Instagram / TikTok**: atualize o link da bio de `@donaliustore` e `@donaliu28`.

## Lembrete antes de publicar em produção

- Confirme com a **Carol Dias** a autorização de uso das fotos das modelos/clientes e os preços/estoque atuais antes de ativar o domínio oficial.
