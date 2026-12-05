# 🌹 Buquê Animado

Uma animação romântica feita com **HTML, CSS, JavaScript e GSAP**: um buquê de rosas vermelhas e lírios azuis que "nasce" na tela, com música de fundo, mensagem escrita letra por letra e pétalas caindo. Feito como presente surpresa e totalmente responsivo para celular.

## 🔗 Demo

**[uma-surpresapra-voce.netlify.app](https://uma-surpresapra-voce.netlify.app/)**

Abra pelo celular, toque em **"Toque para abrir"** e deixe o som ligado.

## ✨ O que tem no projeto

- Buquê desenhado em **SVG** gerado por JavaScript (rosas, lírios azuis, folhas, caules, embalagem e laço)
- Animação em sequência com **GSAP Timeline**: embalagem, caules crescendo, folhas, flores desabrochando, texto e subtítulo
- Título animado **letra por letra**, com quebra de linha só entre palavras
- **Pétalas caindo** em loop e leve balanço do buquê
- **Música de fundo** com entrada suave (fade in) e botão de mute
- Tela inicial com botão "Toque para abrir", necessária porque os navegadores bloqueiam áudio automático
- **Responsivo**: funciona em celular em pé e deitado (`100dvh`, `clamp()`, safe-area para iPhone com notch)

## 🛠️ Tecnologias

- HTML5
- CSS3 (media queries, `clamp()`, unidades `dvh`, `env(safe-area-inset-*)`)
- JavaScript (SVG dinâmico via DOM)
- [GSAP 3.12.5](https://gsap.com/) (via CDN)
- Google Fonts: *Great Vibes* e *Quicksand*
- Hospedagem: [Netlify](https://www.netlify.com/)

## 📁 Estrutura

```
Buque_flor/
├── index.html    # estrutura da página
├── style.css     # visual e responsividade
├── script.js     # desenho do buquê, animações e música
├── musica.mp3    # música de fundo
└── README.md
```

## 🚀 Como rodar localmente

1. Clone ou baixe o repositório e abra a pasta no **VS Code**.
2. Instale a extensão **Live Server** (Ritwick Dey).
3. Clique com o botão direito em `index.html` → **Open with Live Server**.
4. Clique em **"Toque para abrir"** para iniciar a animação e a música.

> Também dá para abrir o `index.html` direto no navegador, mas o Live Server recarrega a página sozinho a cada alteração.

### Testar no celular

Com o Live Server rodando e o celular na **mesma rede Wi-Fi**, acesse `http://IP-DO-SEU-PC:5500` no navegador do celular.

## 🎨 Personalização

| O que mudar | Onde |
|---|---|
| Título e mensagem | `index.html` (`#title` e `#subtitle`) |
| Texto da aba e da prévia do link | `index.html` (`<title>`) |
| Cores do fundo | `style.css` (`background` do `body`) |
| Cores das rosas | `script.js` (`palette`) |
| Tons do azul dos lírios | `script.js` (função `createLily`, cores `#1e4fb8` e `#3b82f6`) |
| Quantidade e posição das flores | `script.js` (lista `flowers`: `[tipo, x, y, tamanho]`) |
| Volume da música | `script.js` (`gsap.to(music, { volume: 0.6 ... })`) |
| Quantidade de pétalas | `script.js` (função `startPetals`) |
| Música | substituir o arquivo `musica.mp3` (mantendo o nome) |

Para trocar uma rosa por um lírio (ou o contrário), basta mudar `'rose'` por `'lily'` na lista `flowers`.

## 🌐 Deploy

O projeto é estático, então basta arrastar a pasta inteira (incluindo o `musica.mp3`) em [app.netlify.com/drop](https://app.netlify.com/drop). Também funciona no GitHub Pages (*Settings → Pages*).

## 📝 Observações

- A música só toca após o clique no botão inicial (regra dos navegadores).
- O `musica.mp3` tem cerca de 8 MB, então a primeira abertura pode demorar um pouco no 4G. Se quiser deixar mais leve, comprima o áudio para um arquivo menor.
- Use apenas músicas que você tenha direito de usar, principalmente se o repositório for público.

## 💌 Autor

Feito com carinho por **Pablo Inacio** · [GitHub](https://github.com/pinaciolopes)
