# Stuart e o Caminho — Jogo de Labirinto Interativo (`maze-game`)

**Demo online:** [labirinto-rho.vercel.app](https://labirinto-rho.vercel.app)

![Preview de maze-game](./docs/preview.png)

| Tabuleiro 50×50 em Ação | Exploração & Contador de Movimentos |
| :---: | :---: |
| ![Tabuleiro 50×50 em Ação](./docs/preview-2.png) | ![Exploração & Contador de Movimentos](./docs/preview-3.png) |


Jogo 2D de aventura e labirinto no navegador construído com **Next.js 15 + React 19**, onde o jogador guia o personagem **Stuart** em um tabuleiro 50×50 até conquistar o castelo.

## O que é

Um jogo interativo de exploração em grade (*grid-based*) com geração dinâmica de mapa, obstáculos, rio, terreno de lama/capim, objetivo obrigatório (**Excalibur**) e HUD em tempo real com contador de movimentos — acompanhado de suíte de testes unitários para a lógica do jogo.

## Qual necessidade atende

Desenvolvido como projeto prático de lógica de programação e front-end interativo, o projeto atende ao objetivo de separar **lógica pura de jogo** (`gameLogic.mjs` testável fora do navegador) da **camada visual reativa** em React/Next.js, exercitando detecção de colisões, geração procedural sem sobreposição, eventos de teclado e responsividade.

## O que oferece

- **Tela inicial interativa (`TelaPrincipal`):** abertura estilizada com cursor customizado em dispositivos com mouse.
- **Tabuleiro 50×50 gerado dinamicamente (`gameLogic.mjs`):** posicionamento único e sem conflitos para o jogador, a espada Excalibur, obstáculos, rio, portões do castelo e áreas de lama/capim.
- **Progressão com objetivo obrigatório:** é necessário encontrar a **Excalibur** antes de conseguir cruzar o portão e conquistar o castelo.
- **HUD e contador de movimentos (`RepGame`):** acompanha em tempo real a quantidade de passos dados até a vitória e permite reiniciar partidas rapidamente.
- **Testes automatizados (`tests/gameLogic.test.mjs`):** validações unitárias para geração de posições e regras do tabuleiro.

## Como usar

### Requisitos
- **Node.js 18+** e **npm**

### Instalação e execução local
```bash
# 1. Clonar o repositório
git clone https://github.com/vnz1nx/maze-game.git
cd maze-game

# 2. Instalar dependências
npm install

# 3. Iniciar o jogo em modo desenvolvimento
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador e clique para iniciar a partida.

### Controles no jogo
- **Setas do teclado (`↑`, `↓`, `←`, `→`):** movimentam o personagem Stuart célula a célula pelo mapa.
- **Objetivo:** desvie dos obstáculos e do rio, encontre a **Excalibur** e leve Stuart até a entrada do castelo com o menor número possível de movimentos.

### Executar os testes da lógica
```bash
node --test tests/gameLogic.test.mjs
```

### Stack principal
- **Framework:** Next.js 15, React 19, JavaScript (ESM)
- **Testes:** Node.js Test Runner (`tests/gameLogic.test.mjs`)

## Decisões Técnicas & Aprendizados

- **Motor de regras desacoplado da UI (`app/jogo/gameLogic.mjs`):** isolar a geração do tabuleiro 50×50, colisão e áreas especiais em módulo ES puro permitiu escrever testes unitários com o `node:test` nativo sem depender de DOM ou frameworks extras.
- **Geração sem sobreposição com conjunto de posições proibidas (`Set`):** o uso de lookup `O(1)` (`positionKey(row, col)`) evita colisões entre jogador, Excalibur, obstáculos, rio e portão do castelo.
- **Higiene de build e CI:** removidos artefatos de build do controle de versão (`.next/`) e adicionado workflow no GitHub Actions validando testes unitários e build de produção a cada push.
