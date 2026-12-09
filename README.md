# Moído e Crema

Dois sites vitrine em que a rolagem conduz a história. Cada um é um projeto Vite independente; um único workflow do GitHub Actions monta os dois e publica no GitHub Pages a cada envio para a `main`.

| Site | O que é | No ar |
|---|---|---|
| **Moído** | Hamburgueria de smash burger: o lanche se desmonta e é prensado na chapa conforme a rolagem | [abrir](https://guisantosss.github.io/MeusSites/moido-site/) |
| **Crema** | Café de especialidade: um filme de seis etapas, da cereja à xícara, controlado pela rolagem | [abrir](https://guisantosss.github.io/MeusSites/cafe-site/) |

As duas marcas são fictícias, criadas para portfólio.

## Moído

![Abertura do Moído: título gigante com o hambúrguer entre as duas linhas](docs/moido-abertura.webp)

| | |
|---|---|
| ![A chapa: mão prensando a carne, com o texto 250 graus e 3 segundos de pressão](docs/moido-chapa.webp) | ![Cardápio em comandas com preços](docs/moido-cardapio.webp) |

## Crema

![Abertura do Crema: cereja de café em fundo escuro e o título Crema](docs/crema-abertura.webp)

| | |
|---|---|
| ![Etapa 3, Torra: grão de café em brasa](docs/crema-torra.webp) | ![Escolha o seu café: lista de origens e pacote do produto](docs/crema-cafes.webp) |

## Destaques técnicos

- **Animação por sequência de quadros em `<canvas>`**, sincronizada com a rolagem pelo GSAP ScrollTrigger e suavizada com Lenis. O Moído usa 288 quadros em três cenas; o Crema monta um filme único de seis etapas.
- **Carregamento sob demanda no Crema.** Os quadros são decodificados perto do ponto da rolagem; se o quadro pedido ainda não chegou, aparece o mais próximo já pronto e o exato entra com prioridade.
- **Celular com material próprio:** quadros recortados e mais leves para tela em pé, e layouts que trocam conforme a proporção da tela (no Moído, o cardápio vira carrossel de arrastar).
- **Respeito a "reduzir movimento"** (`prefers-reduced-motion`) e fontes servidas pelo próprio site.
- **Pipeline de mídia automatizado.** Imagens e clipes foram gerados com IA (Gemini e Google Flow); scripts próprios extraem os quadros, medem a cor de fundo de cada cena e reescrevem a configuração do site, para a imagem emendar no fundo da página sem borda.
- **Deploy contínuo:** o workflow descobre sozinho cada pasta com `package.json`, monta e publica, com as actions fixadas por commit.

## Tecnologias

Vite · TypeScript (Moído) · GSAP (ScrollTrigger, SplitText, DrawSVG) · Lenis · Three.js (brasas do Moído) · GitHub Actions · GitHub Pages

## Rodar localmente

Com Node 22 ou mais novo, dentro da pasta de um dos sites:

```bash
npm install
npm run dev       # servidor de desenvolvimento
npm run build     # gera dist/
npm run preview   # serve o dist/
```

## Estrutura

```
MeusSites/
├── moido-site/              # Moído (Vite + TypeScript)
├── cafe-site/               # Crema (Vite)
├── docs/                    # imagens deste README
└── .github/workflows/
    └── deploy.yml           # monta os dois sites e publica no GitHub Pages
```
