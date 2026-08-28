<div align="center">
  <img src="https://api.dicebear.com/7.x/bottts/svg?seed=AndreyGoulart" width="80" height="80" alt="Ícone do Projeto" />
  <h1>Equipe de Talentos • Residência Full Stack 5.0</h1>
  <p>Vitrine interativa e responsiva do time de Estudantes de Software desenvolvida com arquitetura Data-Driven em JavaScript Vanilla.</p>

  <p>
    <img src="https://img.shields.io/badge/Status-Concluído-009FE3?style=for-the-badge" alt="Status" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/HTML5-Semântico-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Modern_Grid-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/Deploy-GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white" alt="Deploy" />
  </p>
</div>

---

## 📌 Sobre o Projeto

A **Equipe de Talentos** é uma aplicação web desenvolvida para apresentar de forma estruturada e interativa os 14 alunos da **Residência Full Stack 5.0**.

A interface adota a identidade visual oficial do programa corporativo (azul ciano `#009FE3` e azul marinho `#002137`), oferecendo filtragem em tempo real por especialidade técnica e pesquisa textual instantânea sem dependência de bibliotecas ou frameworks externos.

🔗 **Acesse a demonstração online:** [https://andreygomesg.github.io/equipe-talentos/](https://andreygomesg.github.io/equipe-talentos/)

---

## ⚡ Funcionalidades

- **Renderização Dinâmica via DOM:** Utilização da tag nativa `<template>` para instanciar componentes de forma desacoplada a partir de um array de objetos estruturado.
- **Ordenação Alfabética Automática (A-Z):** Tratamento nativo com `localeCompare('pt-BR')`, garantindo ordenação correta mesmo com inclusão de novos integrantes.
- **Filtros por Especialidade Técnica:** Separação dinâmica por áreas de atuação (*Front-end*, *Back-end*, *Dados & SQL*, *DevOps, QA & Sec*).
- **Busca em Tempo Real:** Pesquisa reativa que avalia nome, especialidade, atribuição e stack técnica (`skills`).
- **Layout Responsivo e Acessível:** Grid fluido com CSS moderno (`auto-fill` e `minmax`), contrastes calibrados e semântica adequada para leitores de tela.

---

## 🛠️ Tecnologias e Conceitos

- **HTML5:** Estruturação semântica, `<template>` nativo e acessibilidade (`aria-live`).
- **CSS3:** Variáveis CSS (Design Tokens), CSS Grid, Flexbox e estados de transição suaves.
- **JavaScript (ES6+):** Manipulação de DOM nativa, métodos funcionais de array (`.filter()`, `.sort()`, `.forEach()`) e clonagem de nós com `cloneNode(true)`.
- **DiceBear API:** Geração dinâmica e padronizada de avatares vetoriais em SVG.

---

## 📁 Estrutura de Arquivos

```text
├── index.html        # Marcação semântica e template do card de desenvolvedor
├── style.css         # Design tokens, tipografia e estilização do grid
├── script.js         # Base de dados dos integrantes e lógica reativa de filtragem
└── README.md         # Documentação técnica do projeto