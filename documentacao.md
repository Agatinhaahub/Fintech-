# Relatório Técnico de Desenvolvimento - Orbix Fintech Solutions 💳

Este documento descreve a arquitetura técnica, decisões de design e soluções de desenvolvimento implementadas para a interface web do projeto **Orbix - Fintech Solutions**, um sistema de controle financeiro voltado para fintechs.

---

## 1. Arquitetura de Arquivos e Estrutura

O projeto foi construído seguindo a separação de conceitos padrão de desenvolvimento web. Toda a estrutura do layout está presente nos arquivos HTML semanticamente divididos, e os refinamentos estéticos de estilo estão centralizados em uma folha de estilo única (`style.css`).

A distribuição dos arquivos se dá da seguinte forma:
* `index.html` — Painel administrativo consolidado (Dashboard) contendo o resumo de saldos, fluxo de caixa mensal e lista de lançamentos recentes.
* `nova-receita.html` — Interface de entrada de dados para cadastrar receitas financeiras, com suporte a categorização rápida.
* `nova-despesa.html` — Formulário de saídas financeiras com checagem de recorrência e alertas visuais de teto de orçamento.
* `transacoes.html` — Extrato completo e detalhado de movimentações, com área para filtros de pesquisa e controles de paginação.
* `transferencia.html` — Módulo para realização de transferências internas entre diferentes tipos de contas (corrente, poupança e investimentos).
* `configuracoes.html` — Central de preferências do sistema, permitindo edição cadastral, alteração de avatar e toggles de layout.
* `style.css` — Estilos específicos que estendem a biblioteca CSS base, contendo as declarações de tipografia, animações vetoriais e efeitos interativos.

---

## 2. Decisões de Design e Identidade Visual

A interface adota a estética de painéis financeiros modernos (Fintechs), focada em usabilidade, contraste adequado e legibilidade:
* **Tipografia:** Uso da família de fontes **Inter** (via Google Fonts), uma tipografia sem serifa altamente legível em telas digitais de vários tamanhos.
* **Paleta de Cores:**
  * **Fundo de Tela (Área Principal):** `#F8FAFC` (Slate 50) para um aspecto neutro e limpo.
  * **Barra de Navegação (Sidebar):** Azul-escuro profundo (`#0B0F19`) para delimitar a estrutura de comandos e transmitir estabilidade e profissionalismo.
  * **Cor de Destaque / Itens Ativos:** Roxo/Indigo (`#5850EC` / `#6366F1`) para chamar atenção aos elementos ativos e ações principais do sistema.
  * **Cores Semânticas:** Verde Esmeralda (`#10B981`) para representar saldos positivos/receitas e Vermelho/Rosa (`#EF4444`) para representar saídas/despesas.
* **Micro-interações:** Cards de resumo e itens de lista contam com transações de escala suaves (`transition: all 0.3s cubic-bezier`) ao passar o mouse, fornecendo feedback visual imediato ao usuário.

---

## 3. Soluções Técnicas Implementadas

### A. Menu Mobile Colapsável com Pure CSS (Checkbox Hack)
Para eliminar a necessidade de scripts de terceiros na manipulação do DOM e tornar a interface leve, a abertura e o fechamento do menu em dispositivos móveis foram feitos utilizando apenas HTML e seletores CSS. 
* Um `<input type="checkbox">` oculto controla o estado da Sidebar.
* Utilizando a propriedade `peer` e `peer-checked` do Tailwind CSS, a marcação do checkbox através do botão de hambúrguer faz com que a Sidebar mude sua propriedade de translação (`translate-x-0`), deslizando para dentro da tela de forma suave.
* Um elemento de máscara com desfoque de fundo (*backdrop blur*) é exibido e fecha o menu caso o usuário clique fora da barra de navegação.

### B. Gráfico de Gastos em SVG Nativo
A representação do gráfico de linha na Dashboard Principal foi realizada através de um elemento vetorial **SVG inline responsivo**, otimizado para o tempo de carregamento e sem custos adicionais de renderização.
* A linha do gráfico utiliza caminhos com curvas de Bézier cúbicas (`C` command) para criar uma curvatura contínua entre os pontos.
* Um elemento `<linearGradient>` aplica um efeito de cor roxa semitransparente abaixo da linha de fluxo, aumentando a percepção visual do volume financeiro ao longo do período representado.
* A animação de traçado (`stroke-dasharray`) é ativada via CSS ao carregar a tela, desenhando a linha dinamicamente.
