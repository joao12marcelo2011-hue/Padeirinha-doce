# Padeirinha Doce — Padaria & Pastelaria (Porto)

Site oficial estático pronto para publicação no **GitHub Pages** (gratuito), **Vercel** ou **Netlify**.

## O que está incluído

- `index.html` — Site completo e autossuficiente (`1,87 MB`, 12 imagens otimizadas já embutidas: 9 fotos editoriais + 3 fotos reais da vitrine e esplanada), cardápio completo em euros com aprovações reais do Uber Eats, modo bilíngue **PT / EN**, SEO + Open Graph + JSON-LD `Bakery`, cesto de encomendas (Recolha / Entrega), integração inteligente com Uber Eats e **Painel da Padaria** (`PIN: 2000`) com exportação CSV.
- `robots.txt` — Instruções de indexação para o Google.
- `sitemap.xml` — Mapa do site para o Google Search Console.
- `site.webmanifest` — Metadados para atalho mobile (PWA básico).
- `CNAME.example` — Modelo para domínio próprio (renomeie para `CNAME` após registar o domínio).

## 1. Publicar no GitHub Pages (grátis) para apresentar aos donos

1. Crie um repositório público no GitHub (ex.: `padeirinha-doce-site`).
2. Clique em **Add file > Upload files** e envie todos os ficheiros desta pasta.
3. Clique em **Commit changes**.
4. Vá em **Settings > Pages**.
5. Em **Source**, escolha **Deploy from a branch** → `main` → `/ (root)` → **Save**.
6. Em 1–2 minutos, o site ficará no ar em:
   `https://SEU-USUARIO.github.io/padeirinha-doce-site/`

## 2. Ligar um domínio próprio `.pt` (ex.: `padeirinhadoce.pt`)

1. Registe o domínio em nome da empresa (`Padeirinha Doce - Padaria e Pastelaria, Lda`) no **DNS.pt** ou registrador autorizado, adicionando o seu contacto como gestor técnico.
2. No GitHub, renomeie `CNAME.example` para `CNAME` contendo apenas o domínio.
3. No painel DNS do domínio, crie:
   - 4 registos **A** (`@`) → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 registo **CNAME** (`www`) → `SEU-USUARIO.github.io`
4. Ative **Enforce HTTPS** em **Settings > Pages**.

## 3. Ligar no Google & Operação em Produção

- **Perfil da Empresa no Google:** adicione o novo site no campo **Website** (atualmente vazio no Google Maps).
- **Google Search Console:** valide o domínio e submeta `sitemap.xml`.
- **Painel da Padaria em tempo real:** na prévia, os pedidos ficam no `localStorage` do navegador. Em produção, ligue o envio do cesto a **WhatsApp Business**, **Google Sheets (Apps Script)**, **Formspree** ou **Supabase/Firebase**.
- **Fotografias:** confirme com os proprietários a autorização para manter as fotos reais e substitua as imagens editoriais quando houver sessão fotográfica própria.
