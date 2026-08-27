# Relatório de Responsividade e Acessibilidade — Pedro (Frontend)

Este relatório avalia a qualidade da experiência visual, responsividade em dispositivos variados e conformidade com acessibilidade básica (WCAG 2.1 AA) nos frontends `noninferential` e `controlled-demo`.

---

## 1. Avaliação de Responsividade

### A. Layout e Grid Fluidos
- **Dispositivos Móveis (320px - 768px):**
  - As seções verticais se adaptam em colunas únicas (`flex-direction: column` / `grid-template-columns: 1fr`).
  - O painel de controles e os grids de metadados se reorganizam sem provocar rolagem horizontal global na página.
- **Desktops e Telas Largas (1024px+):**
  - O grid do `controlled-demo` distribui os 4 cards em visualização de matriz (2x2 ou 4x1), facilitando a comparação direta.
  - O Canvas de ECG ajusta sua largura de forma proporcional via container relativo.

### B. Elementos Gráficos e Canvas
- O Canvas de sinal ECG possui atributo `width` e `height` bem delimitados com estilo CSS `max-width: 100%`, garantindo que o traçado técnico permaneça nítido sem esticar desproporcionalmente.

---

## 2. Avaliação de Acessibilidade (WCAG 2.1)

### A. Estrutura Semântica e Hierarquia
- **HTML Semântico:** Utilização rigorosa das tags `<header>`, `<main>`, `<section>`, `<article>`, `<details>` e `<footer>`.
- **Hierarquia de Títulos:** Cada página conta com exatamente um elemento `<h1>`, seguido por `<h2>` estruturados e associados aos painéis via `aria-labelledby`.

### B. Contraste de Cores
- **Paleta de Alto Contraste:**
  - Fundo escuro tecnológico (`#0d1726` / `#0f172a`) com textos em branco/cinza claro (`#f8fafc` / `#e2e8f0`).
  - Razão de contraste superior a **7:1**, atendendo ao nível AAA da WCAG para legibilidade de texto.
  - Elementos de destaque em Ciano (`#55d8e8`) e Dourado (`#f2b95b`).

### C. Navegação por Teclado e Foco Visível
- **Navegação com Tab:** Todos os elementos interativos (`<button>`, `<input>`, `<details>`) são acessíveis via tecla `Tab`.
- **Indicador de Foco (`:focus-visible`):** Os botões possuem estilo de foco visível com contorno em contraste destacado.
- **Leitores de Tela (`aria-*`):**
  - Atributos `role="status"` e `aria-live="polite"` aplicados nas mensagens dinâmicas de retorno da API.
  - O elemento Canvas possui `role="img"` e `aria-label` descritivo.

### D. Clareza de Mensagens
- As mensagens de erro e limitação evitam termos extremamente enigmáticos e apresentam explicações diretas ao usuário (ex: *"A classificação automática permanece indisponível."* / *"Demonstração controlada. Uso clínico não autorizado."*).
