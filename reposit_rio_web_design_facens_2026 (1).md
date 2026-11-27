# 🌐 Web Design — Portfólio e Base de Conhecimento (FACENS 2026)

Repositório centralizador contendo anotações de aula, resumos teóricos, guias de boas práticas, exemplos de código-fonte, referências bibliográficas e o histórico completo das atividades práticas desenvolvidas ao longo do semestre na disciplina de **Web Design**, ministrada pelo Prof. **Deivison S. Takatu**.

---

## 📑 Índice

1. [Conteúdos Trabalhados no Semestre (Resumo & Anotações)]
  - [Módulo 01: Ambiente de Desenvolvimento, Git e GitHub]
  - [Módulo 02: Fundamentos de HTML5 & Semântica]
  - [Módulo 03: Mídias, Tabelas, Listas e Formulários]
  - [Módulo 04: Estilização Moderna com CSS]
  - [Módulo 05: Interatividade e Manipulação do DOM com JavaScript]
2. [Projetos e Atividades Desenvolvidas]
  - [Atividade 01: Configuração de Ambiente & Versionamento Semântico]
  - [Atividade 02: Estrutura Básica HTML5 (Tema: Brawl Stars)]
  - [Atividade 03 (Tarefa 4): Mídias, Tabelas e Estilização Inicial (Tema: Brawl Stars)]
  - [Atividade 04 (Trabalho 5): Landing Page Comercial — Rosita Doces (v1)]
  - [Atividade 05 (Trabalho 6): Website Completo — Rosita Doces Artesanais (v2)]
3. [Estrutura de Pastas Sugerida]
4. [Referências Bibliográficas e Materiais de Apoio]

---

## 📚 Conteúdos Trabalhados no Semestre (Resumo & Anotações)

### Módulo 01: Ambiente de Desenvolvimento, Git e GitHub
- **Visual Studio Code (VS Code):** Configuração de workspace (`Open Folder`), organização modular dos arquivos (`index.html`, `style.css`, `script.js`) e uso da extensão **Live Server** para visualização em tempo real.
- **Separação de Responsabilidades (SoC):**
  - `index.html` $\rightarrow$ Estrutura e conteúdo semântico.
  - `style.css` $\rightarrow$ Aparência, layout responsivo e identidade visual.
  - `script.js` $\rightarrow$ Comportamento dinâmico e interatividade.
- **Fluxo de Controle de Versão (Git & GitHub):**
  ```bash
  # Fluxo padrão aplicado nas entregas
  git init
  git add .
  git commit -m "Adiciona estrutura inicial da página"
  git branch -M main
  git remote add origin <URL_DO_REPOSITORIO>
  git push -u origin main
  ```
- **Versionamento Semântico (`MAJOR.MINOR.PATCH`):**
  - **MAJOR (`1.0.0` $\rightarrow$ `2.0.0`):** Mudanças estruturais significativas.
  - **MINOR (`0.1.0` $\rightarrow$ `0.2.0`):** Inclusão de novas funcionalidades compatíveis.
  - **PATCH (`0.0.1` $\rightarrow$ `0.0.2`):** Pequenas correções de bugs e ajustes visuais.

---

### Módulo 02: Fundamentos de HTML5 & Semântica
- **Anatomia de um Documento HTML5:**
  - `<!DOCTYPE html>`: Declaração do padrão HTML5.
  - `<html lang="pt-BR">`: Definição do idioma principal para navegadores e leitores de tela.
  - `<head>`: Metadados (`<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`), título (`<title>`) e vínculos externos (`<link rel="stylesheet" href="style.css">`).
  - `<body>`: Conteúdo visível da aplicação.
- **Hierarquia Tipográfica e Formatação:**
  - Títulos hierárquicos de `<h1>` (título principal) até `<h6>`.
  - Parágrafos (`<p>`), quebras de linha (`<br>`) e tags de formatação (`<b>`, `<i>`, `<u>`, `<strike>`, `<sub>`, `<sup>`).
- **Tags Semânticas Modernas:** Substituição de excesso de `<div>` por tags com significado estrutural: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`.

---

### Módulo 03: Mídias, Tabelas, Listas e Formulários
- **Hiperlinks (`<a>`):** Navegação interna por âncoras e links externos com `target="_blank"`.
- **Elementos Multimídia:**
  - Imagens: `<img src="..." alt="Descrição acessível" width="..." height="...">`.
  - Vídeo e Áudio nativos: `<video controls>` e `<audio controls>`.
- **Listas Estruturadas:**
  - Ordenadas (`<ol>` + `<li>`) e Não Ordenadas (`<ul>>` + `<li>`).
- **Tabelas (`<table>`):** Estruturação tabular utilizando `<thead>`, `<tbody>`, `<tfoot>`, linhas (`<tr>`), cabeçalhos (`<th>`) e células de dados (`<td>`).
- **Formulários Interativos:** Campos de entrada (`<input>`), áreas de texto (`<textarea>`) e botões de ação (`<button>`).

---

### Módulo 04: Estilização Moderna com CSS
- **Formas de Aplicação:** Inline, Interno (`<style>`) e Externo (`style.css` — boa prática recomendada).
- **Seletores e Especificidade:** Seletores de tag, classes (`.classe`) e identificadores únicos (`#id`).
- **Box Model & Tipografia:** Controle de `margin`, `padding`, `box-sizing: border-box`, `border-radius`, `font-family`, `font-size`, `font-weight` e `color`.
- **Layouts Modernos & Responsividade:**
  - **Flexbox:** `display: flex`, `flex-wrap`, `justify-content`, `align-items` e `gap`.
  - **Media Queries (`@media`):** Adaptação fluida para dispositivos móveis, tablets e desktops, aliada a `max-width` e `margin: 0 auto`.
- **Efeitos Visuais e Camadas:** `linear-gradient`, `box-shadow`, `object-fit`, `object-position`, `opacity`, `visibility`, `z-index`, `scroll-behavior: smooth` e animações suaves com `transition` e `transform`.

---

### Módulo 05: Interatividade e Manipulação do DOM com JavaScript
- **Seleção de Elementos:** `document.querySelectorAll(".slide")` para capturar coleções de elementos HTML.
- **Manipulação de Classes:** `element.classList.add("active")` e `element.classList.remove("active")` para controle visual dinâmico.
- **Temporizadores e Eventos:** Uso de `setInterval()` para rotação automática de carrosséis e eventos de clique (`onclick`) para navegação manual e integração com APIs externas (ex.: geração dinâmica de links do WhatsApp).

#### 💡 Exemplo Prático de Código-Fonte (Carrossel Dinâmico usado nas aulas/projetos)
```javascript
let slideAtual = 0;
const slides = document.querySelectorAll(".slide");

function mostrarSlide(numero) {
  if (numero >= slides.length) {
    numero = 0;
  }
  if (numero < 0) {
    numero = slides.length - 1;
  }

  slides[slideAtual].classList.remove("active");
  slides[numero].classList.add("active");
  slideAtual = numero;
}

function mudarSlide(direcao) {
  mostrarSlide(slideAtual + direcao);
}

function irParaSlide(numero) {
  mostrarSlide(numero);
}

// Alternância automática a cada 3 segundos
setInterval(() => {
  mudarSlide(1);
}, 3000);
```

---

## 🚀 Projetos e Atividades Desenvolvidas

Abaixo está o registro fiel de todas as entregas práticas realizadas pelo grupo durante o semestre, preservando exatamente a estrutura, temas, versões e links originais.

---

### Atividade 01: Configuração de Ambiente & Versionamento Semântico
- **Versão Documentada:** `v1.0.0`
- **Objetivo:** Configurar o ambiente de desenvolvimento no Visual Studio Code, estruturar a tríade de arquivos (`index.html`, `style.css`, `script.js`) e dominar o fluxo de versionamento com Git, commits descritivos e tags de versão (`0.0.1` $\rightarrow$ `0.1.0` $\rightarrow$ `1.0.0`).
- **Principais Conceitos:** `Open Folder`, inicialização de repositório Git, `commit`, `push` e Versionamento Semântico (`MAJOR.MINOR.PATCH`).

---

### Atividade 02: Estrutura Básica HTML5 (Tema: Brawl Stars)
- **Versão Documentada:** `v1.0.0`
- **Repositório Original:** [github.com/luisfernandoelias2-dotcom/Web-desing](https://github.com/luisfernandoelias2-dotcom/Web-desing)
- **Descrição:** Desenvolvimento de uma página temática sobre o jogo *Brawl Stars* aplicando a estrutura fundamental de `<head>` e `<body>`.
- **Elementos Implementados:**
  - Configuração de `lang="pt-BR"`, `UTF-8` e `viewport`.
  - Hierarquia completa de cabeçalhos (`<h1>` a `<h6>`) com diferentes alinhamentos.
  - Três links externos (`target="_blank"`) para o site oficial, YouTube e Instagram.
  - Formatação de texto (`<b>`, `<i>`, `<u>`, `<strike>`, `<sub>`, `<sup>`), estilização com `<font>`, quebra de linha (`<br>`) e imagem com atributos `alt`, `width="600"` e `height="400"`.

---

### Atividade 03 (Tarefa 4): Mídias, Tabelas e Estilização Inicial (Tema: Brawl Stars)
- **Versão Documentada:** `v1.0.0`
- **Repositório Original:** Projeto Web Design - Brawl Stars (GitHub — Dyulian Yuji Muramatsu de Faria)
- **Descrição:** Construção de uma página organizada em quadrantes através de uma tabela estrutural (`<table width="100%">`) reunindo recursos multimídia e CSS inicial.
- **Elementos Implementados:**
  - **Estrutura Tabular:** Uso de `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>` e `<td>`, incluindo uma subtabela `3x3` listando Brawlers (*Shelly*, *Colt*), suas classes e raridades.
  - **Multimídia:** Inserção de imagens (`<img>`), `<video controls>` e `<audio controls>`.
  - **Listas e Formulário:** Listas ordenadas (`<ol>`) e não ordenadas (`<ul>`), links externos e formulário de contato (Nome, E-mail, Mensagem).
  - **CSS3:** Vinculação de `style.css` externo e estilização interna da classe `.pqBS` com destaque em amarelo, borda lateral, `border-radius`, `padding` e sombra.

---

### Atividade 04 (Trabalho 5): Landing Page Comercial — Rosita Doces (v1)
- **Versão Documentada:** `v0.2.0`
- **Repositórios Originais:**
  - [github.com/luisfernandoelias2-dotcom/AC2---web-design](https://github.com/luisfernandoelias2-dotcom/AC2---web-design)
  - [github.com/jyuan0716/trabalho/blob/main/index.html](https://github.com/jyuan0716/trabalho/blob/main/index.html)
- **Descrição:** Criação de um website comercial para a confeitaria artesanal **Rosita Doces**, fundada por Dona Rosemeire após sua aposentadoria.
- **Elementos Implementados:**
  - **Cabeçalho Fixo:** Links de navegação (`HOME`, `EMPRESA`, `PRODUTOS`, `BLOG`, `RECEITAS`) e botões de ação (`FALE CONOSCO`, `PEDIR ORÇAMENTO`).
  - **Carrossel Interativo:** 3 slides com setas laterais, indicadores em pontos e rotação automática via `setInterval()` em JavaScript.
  - **Seção Institucional ("Sobre Nós" & "Nosso Propósito"):** Bloco narrativo destacado com fundo suave e cantos arredondados.
  - **Catálogo e WhatsApp:** Cartões de produtos (*Goiabada*, *Doce de Leite*, *Doces de Frutas*) com botão individual `"Quero este produto"` integrado ao WhatsApp via `script.js`.

---

### Atividade 05 (Trabalho 6): Website Completo — Rosita Doces Artesanais (v2)
- **Versão Documentada:** `v0.2.0`
- **Repositório Original:** [github.com/luisfernandoelias2-dotcom/AC2---webdesign](https://github.com/luisfernandoelias2-dotcom/AC2---webdesign)
- **Descrição:** Evolução visual e estrutural da página da **Rosita Doces Artesanais**, com identidade visual refinada em tons de vinho e dourado, layout responsivo completo e seções detalhadas.
- **Elementos Implementados:**
  - **Header & Hero Slider:** Logotipo centralizado (`Rosita Doces Artesanais - Desde 2024`), navegação para *Início*, *Menu*, *Encomendas* e *Quem Somos*, e carrossel principal com controles manuais e automáticos.
  - **Seção Nossas Especialidades:** Divisão em quatro categorias (*Bolos Artesanais*, *Geladinhos*, *Doces Gourmet* e *Salgados*) com descrições e botões CTA (`"CONHEÇA NOSSOS DOCES"`).
  - **Seção Conheça Nossa História:** Narrativa da trajetória de Dona Rosemeire combinada com fotografia temática e botão `"DESCUBRA NOSSA HISTÓRIA"`.
  - **Rodapé Completo (`<footer>`):** Slogan *"Uma experiência em cada garfada."*, menu secundário de navegação e aviso de direitos autorais (`© 2024–2026 Rosita Doces Artesanais`).
  - **CSS3 & JS Avançados:** Uso de `Flexbox`, `Media Queries`, `linear-gradient`, `object-fit`, `transition`, `transform`, `z-index` e integração dinâmica com WhatsApp via `<textarea>` e botões de encomenda.

---

## 📁 Estrutura de Pastas Sugerida

```text
web-design-facens-2026/
├── README.md
├── aulas-e-resumos/
│   ├── 01-ambiente-vscode-git-github.md
│   ├── 02-fundamentos-html5-semantica.md
│   ├── 03-midias-tabelas-formularios.md
│   ├── 04-css3-seletores-flexbox-responsividade.md
│   └── 05-javascript-dom-eventos.md
└── projetos/
    ├── atividade-01-versionamento-git/
    ├── atividade-02-html-basico-brawl-stars/
    ├── atividade-03-midias-tabelas-brawl-stars/
    ├── atividade-04-rosita-doces-v1/
    └── atividade-05-rosita-doces-artesanais-v2/
        ├── index.html
        ├── style.css
        ├── script.js
        └── img/
```

---

## 📖 Referências Bibliográficas e Materiais de Apoio

### Materiais Didáticos da Disciplina (FACENS — 2026)
- **TAKATU, Deivison S.** *Aula 01 - Apresentação da Disciplina*. Sorocaba: Centro Universitário FACENS, 2026. Slides de aula.
- **TAKATU, Deivison S.** *Aula 02 - Introdução a Web Design e Controle de Versões*. Sorocaba: Centro Universitário FACENS, 2026. Slides de aula.
- **TAKATU, Deivison S.** *Aula 03 - Fundamentos do HTML*. Sorocaba: Centro Universitário FACENS, 2026. Slides de aula.
- **TAKATU, Deivison S.** *Aula 04 - Mídias e Estilização em HTML*. Sorocaba: Centro Universitário FACENS, 2026. Slides de aula.
- **TAKATU, Deivison S.** *SEO com HTML*. Sorocaba: Centro Universitário FACENS, 2026. Material didático.
- **TAKATU, Deivison S.** *CSS: seletores, cores, tipografia e layouts básicos*. Sorocaba: Centro Universitário FACENS, 2026. Material didático.
### Repositórios de Aula (Prof. Deivison S. Takatu)
- **HTML:** [github.com/deivisontakatu/aula-html](https://github.com/deivisontakatu/aula-html)
- **CSS:** [github.com/deivisontakatu/aula-css](https://github.com/deivisontakatu/aula-css)
- **SCRUM:** [github.com/deivisontakatu/aula-scrum](https://github.com/deivisontakatu/aula-scrum)
- **JavaScript:** [github.com/deivisontakatu/aula-javascript](https://github.com/deivisontakatu/aula-javascript)
- **Aula React:** [github.com/deivisontakatu/aula-react](https://github.com/deivisontakatu/aula-react)
