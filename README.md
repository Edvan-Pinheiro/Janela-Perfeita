# Janela Perfeita

<p align="center">
  <img src="./docs/assets/banner_hero_1600x900.png" alt="Janela Perfeita - Componente Web de Janela Desktop" width="100%" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-CSS3%20%2B%20JS%20Puro-1ABC9C?style=flat-square" alt="HTML5 CSS3 e JS Puro" />
  <img src="https://img.shields.io/badge/Temas-Espacial%20%2B%20Dark%20Lunar-20232A?style=flat-square" alt="Dois Temas Visuais" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <a href="https://edvan.org/projetos/janela-perfeita/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Projeto-edvan.org-0088FF?style=flat-square" alt="Pagina no edvan.org" /></a>
</p>

Componente web reutilizavel de janela desktop arrastavel em HTML, CSS e JavaScript puro, com tema espacial translucido (`index.html`), variante monocromatica com barra dock inferior (`janela-dark/index.html`), som oficial de inicializacao e modal interno **Sobre**.

---

## O que o projeto entrega

- **Duas variacoes visuais completas:** versao padrao translucida sobre o papel de parede espacial (`wallpaper.png`) e edicao escura monocromatica (`janela-dark/index.html`) sobre o cenario lunar (`001.png`) com dock flutuante inferior.
- **Arraste fluido com limites de tela:** movimentacao real da janela pela barra de titulo via Pointer Events (mouse e toque) nos dois temas, mantendo a janela visivel dentro da viewport.
- **Controles classicos acessiveis:** botoes semanticos para fechar (com atalho de reabertura na area de trabalho), minimizar em barra compacta e maximizar ou restaurar tamanho e posicao.
- **Navegacao interna e modal Sobre:** barra lateral retratil com alternancia de paineis, modal Sobre desacoplado no `body` com suporte a tecla `Escape` e clique fora.
- **Som oficial de inicializacao e atalhos:** arquivo `Inicializacao.mp3` integrado com reproducao segura (sem erros por politica de autoplay) e atalhos de teclado `M` e `R` no tema escuro.

---

## Capturas Reais da Aplicacao

| Tema padrao inicial (Desktop) | Modal Sobre ativo sobre a janela | Variante Janela Dark e dock inferior | Versao mobile responsiva |
| :---: | :---: | :---: | :---: |
| ![Tema padrao desktop](./docs/prints/01_tela_inicial.png) | ![Modal Sobre ativo](./docs/prints/02_em_uso.png) | ![Janela Dark com dock](./docs/prints/03_recursos.png) | ![Mobile 390x844](./docs/prints/04_mobile.png) |

---

## Tecnologias e Estrutura

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 semantico** | Janela modular, paineis laterais, dock global e dialogo modal acessivel |
| **CSS3** | Glassmorphism (`backdrop-filter`), transicoes suaves e layout responsivo sem overflow |
| **JavaScript puro** | Arraste por Pointer Events, controle de estado da janela, audio e atalhos de teclado |

```text
Janela-Perfeita/
├── docs/
│   ├── assets/
│   │   ├── banner_hero_1600x900.png
│   │   ├── icone_512.png
│   │   ├── promo_1x1.png
│   │   └── promo_9x16.png
│   └── prints/
│       ├── 01_tela_inicial.png
│       ├── 02_em_uso.png
│       ├── 03_recursos.png
│       └── 04_mobile.png
├── janela-dark/
│   ├── 001.png
│   ├── ico-J-N.png
│   ├── ico-N-1.png
│   └── index.html
├── index.html
├── Inicializacao.mp3
├── LICENSE
├── README.md
└── wallpaper.png
```

---

## Como Executar Localmente

1. Clone o repositorio:

```bash
git clone https://github.com/Edvan-Pinheiro/Janela-Perfeita.git
cd Janela-Perfeita
```

2. Inicie um servidor HTTP local (ou abra `index.html` diretamente no navegador):

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` para o tema padrao ou `http://localhost:8000/janela-dark/` para a variante escura.

---

## Demonstracao e Portfolio

- **Pagina do Projeto:** [https://edvan.org/projetos/janela-perfeita/](https://edvan.org/projetos/janela-perfeita/)
- **Versao Classica Original:** [https://edvan.org/projetos/projeto/JanelaPERFEITA/](https://edvan.org/projetos/projeto/JanelaPERFEITA/)
- **Portfolio Oficial:** [https://edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [contato@edvan.org](mailto:contato@edvan.org)
