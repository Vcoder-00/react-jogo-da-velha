# Tutorial: Jogo da Velha com React

Este repositório contém a implementação do clássico "Jogo da Velha" (Tic-Tac-Toe), desenvolvida como parte de uma atividade prática baseada na documentação oficial do [React](https://pt-br.react.dev/learn/tutorial-tic-tac-toe).

## 🎯 Objetivo
O objetivo principal desta atividade é aplicar os conceitos fundamentais do React (componentes, props e estado) da forma mais minimalista possível, sem a utilização de frameworks de build (como Vite ou Create React App) ou gestores de pacotes.

## 📋 Requisitos da Atividade
- Implementação baseada no tutorial oficial.
- Limitação estrita a apenas **3 ficheiros**.
- Utilização do React nativamente no código JavaScript (via CDN).
- Sem dependência de ferramentas de build complexas.

## 📂 Estrutura de Ficheiros
O projeto é composto exclusivamente por:

1.  **`index.html`**: Estrutura base que carrega as bibliotecas React, ReactDOM e Babel via CDN, além de definir o ponto de montagem do DOM.
2.  **`style.css`**: Estilização do tabuleiro, dos quadrados e das informações de estado do jogo.
3.  **`script.jsx`**: Lógica completa do jogo, incluindo os componentes `Square`, `Board` e `Game`, utilizando hooks como `useState`.

## 🚀 Como Executar
Como o projeto utiliza React nativo via CDN, não é necessário instalar nada (Node.js ou npm).

1. Faça o download ou clone este repositório.
2. Certifique-se de que os três ficheiros estão na mesma pasta.
3. Abra o ficheiro `index.html` em qualquer navegador moderno.

> **Nota**: Para que o Babel consiga processar o JSX diretamente no navegador, é recomendável abrir o ficheiro através de um servidor local (como a extensão *Live Server* do VS Code) para evitar problemas de política de CORS em alguns navegadores.

## 🛠️ Tecnologias Utilizadas
- [React](https://react.dev/) (via CDN)
- HTML5 e CSS3
