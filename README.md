# 📚 Gabarita

> 🎯 Corrija vestibulares e simulados, compare suas respostas com o gabarito oficial e acompanhe seu desempenho por matéria e área do conhecimento.

O **Gabarita** é uma aplicação web que permite corrigir vestibulares e simulados diretamente pelo navegador. Você pode montar ou importar o gabarito oficial, preencher suas respostas e receber a correção automática, acompanhada de estatísticas detalhadas e um histórico de desempenho.

As correções ficam armazenadas localmente no navegador. O histórico pode ser exportado em JSON para backup ou importado em outro navegador.

---

## ✨ Funcionalidades

- 🏠 **Tela inicial** com atalhos para começar uma correção ou abrir o histórico
- ✏️ **Correção automática** das respostas, comparando cada alternativa com o gabarito
- 📥 **Importação do gabarito por texto**: cole o gabarito oficial e o sistema preenche as questões. Ele reconhece pares como `01 C 19 B 37 B 55 A`, mesmo quando o material está em colunas
- 🔤 **Sequência de alternativas**: também aceita apenas a sequência A–E, separada por espaços ou vírgulas, a partir de uma numeração inicial configurável
- 🎨 **Organização por matéria**: cada questão pode ser classificada com cores próprias (Matemática, Física, História, Português e outras)
- 📊 **Resumo por matéria ou área do conhecimento**: acertos e porcentagem, com ordenação, desempate pelo total de acertos e destaque para 100% de acerto
- 🔍 **Filtros de revisão**: veja todas as questões, apenas as acertadas, apenas as erradas ou apenas as em branco
- 🃏 **Cartões de comparação** entre sua resposta e o gabarito oficial
- 🗂️ **Histórico de correções** com estatísticas gerais, prévia das respostas, revisão completa, edição e exclusão
- 💾 **Exportação e importação** do histórico em JSON, para backup ou para usar em outro navegador
- 📱 **Layout responsivo** para desktop e celular

---

## 🛠️ Tecnologias

- 🌐 **HTML5** para a estrutura da aplicação
- 🎨 **CSS3** para o layout e o visual, em um único arquivo `styles.css`
- ⚡ **JavaScript (ES6+)** puro, sem frameworks, em `app.js`
- 🔤 **Google Fonts** (DM Sans e Manrope) para a tipografia
- 💽 **localStorage** do navegador para armazenamento local das correções

Não há dependências para instalar nem etapa de build.

---

## 🚀 Hospedagem

Aplicação hospedada estaticamente no GitHub Pages:

- https://vinicius-assuncao.github.io/Gabarita/

O site é estático e não requer backend nem autenticação.

---

## 🗄️ Armazenamento dos dados

As correções são armazenadas no `localStorage` do navegador e ficam disponíveis nesse navegador e perfil. Para transferir o histórico ou criar uma cópia de segurança, use as opções de exportação e importação em JSON.

---

## 📁 Estrutura do projeto

```text
Gabarita/
├── index.html             # Estrutura da aplicação
├── app.js                 # Lógica: correção, histórico e estatísticas
├── styles.css             # Estilos e layout responsivo
├── README.md
├── logo_gabarita.png      # Logo e favicon
└── LICENSE               # MIT
```

## 👨‍💻 Autor

**Vinícius Assunção** 🎓

[GitHub](https://github.com/ViniciusAssuncaoSantos)