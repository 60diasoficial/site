# 60 DIAS™ — Página de Vendas

Landing page estática (HTML/CSS/JS puro, sem build, sem dependências) pronta para publicar no **GitHub Pages**.
As fotos do hero já estão embutidas no `index.html`. Logo e código de barras são os arquivos originais.

---

## Conteúdo do pacote

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página em si (abre direto no navegador). |
| `og-image.png` | Imagem de preview ao compartilhar no WhatsApp / Instagram / Facebook / X. |
| `favicon.ico`, `favicon-16.png`, `favicon-32.png` | Ícone que aparece na aba do navegador. |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Ícones para celular / "adicionar à tela inicial". |
| `site.webmanifest` | Configuração de app/ícones. |
| `robots.txt` | Libera os buscadores e aponta o sitemap. |
| `sitemap.xml` | Mapa do site para o Google indexar. |
| `404.html` | Página de erro personalizada. |
| `.nojekyll` | Impede o GitHub de "processar" o site (serve os arquivos como estão). |

---

## ⚠️ Antes de publicar: troque a URL (1 minuto)

Em **4 arquivos** existe um endereço de exemplo: `https://SEU-USUARIO.github.io/60-dias-sem-atalhos`.
Troque pelo endereço real do seu site (veja o passo 3 abaixo para descobrir qual é).

Arquivos a editar (use "localizar e substituir"):
1. `index.html` — nas tags `canonical`, `og:url`, `og:image`, `twitter:image` e no bloco `application/ld+json`.
2. `robots.txt` — na linha `Sitemap:`.
3. `sitemap.xml` — na tag `<loc>`.

> Se você não trocar, a página funciona mesmo assim — só o preview de compartilhamento e o sitemap é que ficam com o endereço errado.

---

## Passo a passo — publicar no GitHub Pages

### 1. Criar o repositório
1. Entre em https://github.com e clique em **New repository**.
2. Dê um nome, por exemplo `60-dias-sem-atalhos`.
3. Deixe **Public** e clique em **Create repository**.

### 2. Subir os arquivos
- **Pelo site (mais fácil):** na página do reppositório clique em **Add file → Upload files**, arraste **todos** os arquivos desta pasta (inclusive o `.nojekyll`) e clique em **Commit changes**.
- **Pelo terminal (alternativa):**
  ```bash
  git init
  git add .
  git commit -m "site 60 dias"
  git branch -M main
  git remote add origin https://github.com/SEU-USUARIO/60-dias-sem-atalhos.git
  git push -u origin main
  ```

### 3. Ligar o GitHub Pages
1. No repositório vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, selecione **main** e pasta **/ (root)**. Clique em **Save**.
4. Aguarde ~1 minuto. O endereço do seu site vai aparecer no topo, no formato:
   `https://SEU-USUARIO.github.io/60-dias-sem-atalhos/`
5. **Volte e troque a URL nos 4 arquivos** (seção acima) com esse endereço real, e suba de novo.

> O nome da pasta no fim da URL é o **nome do repositório**. Se quiser que o site fique em `https://SEU-USUARIO.github.io/` (sem pasta), nomeie o repositório como `SEU-USUARIO.github.io`.

---

## Fazer o Google indexar o site

1. Acesse o **Google Search Console**: https://search.google.com/search-console
2. Clique em **Adicionar propriedade → Prefixo do URL** e cole o endereço do seu site.
3. Para confirmar que o site é seu, escolha o método **Tag HTML**. O Google vai te dar um código tipo:
   `<meta name="google-site-verification" content="abc123...">`
   Cole esse código dentro do `index.html`, na linha que já está pronta (procure por `google-site-verification` — é só descomentar e colar o código). Suba de novo.
4. Volte ao Search Console e clique em **Verificar**.
5. Vá em **Sitemaps**, digite `sitemap.xml` e clique em **Enviar**.
6. Use **Inspeção de URL** → **Solicitar indexação** para acelerar.

> Indexar leva de alguns dias a algumas semanas — é normal. O Bing tem um painel parecido (Bing Webmaster Tools), se quiser cobrir os dois.

---

## Testar o preview de compartilhamento

Depois que o site estiver no ar, teste como ele aparece ao ser compartilhado:
- Facebook / WhatsApp: https://developers.facebook.com/tools/debug/
- X (Twitter): https://cards-dev.twitter.com/validator
- LinkedIn: https://www.linkedin.com/post-inspector/

(Se você atualizar a `og-image.png`, use o "Scrape Again" do Facebook para limpar o cache.)

---

## Domínio próprio (opcional)

1. Compre um domínio (ex.: `60dias.com.br`).
2. Em **Settings → Pages → Custom domain**, digite o domínio e salve (isso cria um arquivo `CNAME`).
3. No painel do seu domínio, aponte um registro **CNAME** para `SEU-USUARIO.github.io`.
4. Marque **Enforce HTTPS** quando aparecer.
5. Atualize a URL nos arquivos (seção lá em cima) para o domínio novo.

---

## Editar a página depois

- **Preço:** procure por `R$` e `DE R$` no `index.html`.
- **Botões de compra:** procure por `href="#"` nos botões "GARANTIR MEUS 60 DIAS" / "QUERO COMEÇAR" e cole o link do seu checkout (Hotmart, Kiwify, etc.).
- **Textos:** tudo é texto puro dentro do `index.html`.

Feito sem atalhos.
