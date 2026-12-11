# Pôster em folhas

Divide uma imagem ou um PDF (uma página ou todas de uma vez) em várias folhas e gera um PDF para imprimir e montar.
Roda 100% no navegador: os arquivos não saem do computador. Instalável (PWA), funciona offline e fala português e inglês.

**Usar agora:** https://leviss64.github.io/poster-em-folhas/

## Capturas de tela

![Tela principal, com a prévia dividida em folhas](docs/screenshots/principal.png)

![Versão em inglês, com polegadas](docs/screenshots/english.png)

![Página de calibração, com réguas e linha de referência de 100 mm](docs/screenshots/calibracao.png)

## O que faz
- Imagem ou PDF por seletor de arquivo, arrastar e soltar ou colar (Ctrl+V). Em PDF com várias páginas, dá para gerar uma página só ou **todas de uma vez**, em um único arquivo, com cada folha identificada pela página de origem.
- Papel A4, A3, A5, Carta, Tabloid (11×17 pol) ou **personalizado**, em retrato ou paisagem.
- Tamanho definido pelo número de folhas ou pelo tamanho final, em **centímetros ou polegadas** (o valor exato é guardado em milímetros; alternar a unidade não arredonda o tamanho).
- Margem, sobreposição para colagem, resolução de 72 a 300 dpi, ajuste preencher/caber/esticar, zoom e arrastar para enquadrar.
- Guias de corte e numeração nas folhas, **mapa de montagem** na primeira página de cada pôster e opção de imprimir em **preto e branco**.
- **Página de calibração** com réguas e linha de referência de 100 mm, para conferir com uma régua de verdade se a impressora está imprimindo em 100%.
- Português e inglês (abre no idioma do navegador, botão EN/PT no topo), tema claro/escuro e cor de destaque personalizável.
- Instalável como aplicativo e offline de verdade: o leitor de PDF já vem no pacote inicial, então até o primeiro PDF abre sem internet.

## Arquivos
- `index.html`: o aplicativo (e o texto de apoio para buscadores)
- `vendor/pdfjs/`: leitor de PDF (pdf.js 5.4.624, Apache 2.0), incluído no pacote inicial do cache offline
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: instalação e cache offline
- `og-image.png`, `robots.txt`, `sitemap.xml`: compartilhamento e indexação
- `docs/screenshots/`: capturas de tela deste README

## Testar no computador
Precisa de http (o leitor de PDF e o service worker não funcionam em `file://`):

    python -m http.server 8000

Abra http://localhost:8000. Imagens funcionam até com dois cliques no arquivo; PDF, não.
Se o PDF não abrir no Windows, o Python pode estar servindo `.mjs` com o tipo errado; use outro servidor (ex.: `npx serve`).

## Publicar (GitHub Pages)
1. Repositório: `leviss64/poster-em-folhas` (privado durante o polimento; torne público antes de ativar o Pages — no plano gratuito o Pages só funciona em repositório público).
2. Settings > Pages > "Deploy from a branch" > `main` / `(root)`.
3. Em ~1 minuto: `https://leviss64.github.io/poster-em-folhas/`.
Alternativas: Cloudflare Pages ou arrastar a pasta em app.netlify.com/drop.

## Antes de divulgar (indexação)
1. Endereço final já configurado: `https://leviss64.github.io/poster-em-folhas/` (em `index.html`, `robots.txt` e `sitemap.xml`).
2. Cadastre o site no Google Search Console e envie o `sitemap.xml`.
3. Opcional: domínio próprio (.com.br) e apontar o DNS para o host.

## Atualizar
Depois de mudar qualquer arquivo, aumente a versão em `sw.js` (`poster-v26` para `poster-v27`);
senão quem já visitou continua vendo a versão em cache.

## Limites conhecidos
- PDF vira imagem (limite do navegador: ~80 megapixels por página); o aviso "limitada pelo navegador" indica quando isso acontece.
- Fontes não embutidas no PDF e alguns PDFs asiáticos podem renderizar com fallback (não incluí `cmaps`/`standard_fonts` para manter leve).
- PDF com senha não abre.
- Em lote muito grande (todas as páginas em 300 dpi), o arquivo final tem dezenas de MB e ocupa isso de memória durante a geração.

## Licença
O código deste projeto está sob a licença GNU Affero General Public License v3.0 (AGPLv3, arquivo `LICENSE`): livre para usar, modificar e distribuir, desde que qualquer versão modificada — inclusive quando oferecida como serviço na web — também seja liberada com o código-fonte sob a mesma licença. O projeto permanece, assim, sempre livre e gratuito.
O leitor de PDF em `vendor/pdfjs/` é o pdf.js, da Mozilla, sob licença Apache 2.0 (arquivo `vendor/pdfjs/LICENSE`); mantenha esse arquivo ao publicar.
