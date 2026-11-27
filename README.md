# evaldosantos.com

Página "about me" em Jekyll, sem tema.

## Editar
- Dados e links: `_config.yml` (preencha o usuário do GitHub/Instagram)
- Currículo: `_data/cv.yml` · PDF em `assets/Evaldo_Santos_CV.pdf`
- Foto: `assets/img/foto.jpg`
- Ícones: `_includes/icons/*.svg` · Visual: `assets/css/style.css`

## Rodar local
```
bundle install
bundle exec jekyll serve
```
http://localhost:4000

## Publicar no GitHub Pages
1. Crie o repositório **público** e suba o conteúdo desta pasta (não a pasta em si) na branch `main`.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)`.
3. Settings → Pages → Custom domain: `evaldosantos.com` (já vem no arquivo `CNAME`).

## Domínios

Domínio principal: **evaldosantos.com**. O GitHub Pages aceita só um domínio por
repositório, então os outros três redirecionam para ele.

### evaldosantos.com + www.evaldosantos.com (no DNS de onde o .com está registrado)
| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| AAAA  | @    | 2606:50c0:8000::153 |
| AAAA  | @    | 2606:50c0:8001::153 |
| AAAA  | @    | 2606:50c0:8002::153 |
| AAAA  | @    | 2606:50c0:8003::153 |
| CNAME | www  | SEU-USUARIO.github.io |

O GitHub redireciona `www.evaldosantos.com` → `evaldosantos.com` sozinho.
Depois que o DNS propagar, marque **Enforce HTTPS** em Settings → Pages.

### evaldosantos.com.br + www.evaldosantos.com.br
O Registro.br não faz redirecionamento de URL. Use o Cloudflare (plano grátis):
1. Adicione `evaldosantos.com.br` no Cloudflare e troque os nameservers no Registro.br pelos que o Cloudflare indicar.
2. No DNS do Cloudflare crie (com a nuvem laranja/proxy **ligada**):
   - A `@` → `192.0.2.1`
   - A `www` → `192.0.2.1`
   (IP fictício; o tráfego nunca chega nele, o redirect acontece antes)
3. Rules → Redirect Rules → crie uma regra:
   - Quando: *All incoming requests*
   - Então: Dynamic redirect → `concat("https://evaldosantos.com", http.request.uri.path)` · status **301** · preservar query string.

### Recomendado
Em GitHub → Settings (da sua conta) → Pages → **Add a domain**, verifique `evaldosantos.com`.
Isso impede que outra pessoa use seu domínio num repositório dela.
