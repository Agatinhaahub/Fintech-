# Orbix - Fintech Solutions 💳

Protótipo de alta fidelidade para a interface web da plataforma **Orbix - Fintech Solutions**. Este projeto foi desenvolvido como um trabalho acadêmico utilizando boas práticas de Front-end, com foco em design responsivo, semântica limpa e alta fidelidade visual baseada no Figma.

## 🚀 Tecnologias Utilizadas

* **HTML5:** Estruturação semântica da página.
* **Tailwind CSS (via CDN):** Estilização ágil e responsiva.
* **CSS3 Customizado:** Estilos específicos como efeitos de hover tátil, animação do gráfico e a barra de navegação responsiva.
* **Font Awesome:** Ícones vetoriais modernos.
* **Google Fonts (Inter):** Tipografia padrão da Fintech.

---

## 📂 Estrutura do Projeto

O projeto está totalmente isolado com separação clara de conceitos:

```text
orbix-dashboard/
├── index.html            # Dashboard principal (Home)
├── nova-receita.html     # Cadastro de receitas
├── nova-despesa.html     # Cadastro de despesas
├── transacoes.html       # Filtros e histórico de transações
├── transferencia.html     # Área de transferências internas
├── configuracoes.html    # Painel de configurações do usuário
├── style.css             # Estilos CSS adicionais e animações
└── README.md             # Documentação do repositório
```

---

## ⚡ Diferenciais do Desenvolvimento

1. **Navegação Estática Conectada:** Todos os links na Sidebar estão interligados para simular a navegação real de uma Single Page Application.
2. **Menu Mobile Sem JavaScript (Pure CSS):** Utilização da técnica *CSS Checkbox Hack* com `peer` e `peer-checked` do Tailwind para abrir/fechar o menu lateral responsivo, eliminando qualquer dependência de JS.
3. **Gráficos SVG de Alta Performance:** O gráfico de linha da dashboard principal foi modelado com caminhos Bézier em SVG nativo e preenchido com gradiente linear semitransparente.
4. **Portabilidade:** O projeto não exige servidores locais (como Node.js/Live Server) para funcionar. É possível abri-lo e demonstrá-lo simplesmente abrindo o arquivo `index.html` diretamente em qualquer navegador.

---

## 💻 Como Visualizar Localmente

1. Faça o clone deste repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
   ```
2. Navegue até a pasta do projeto.
3. Dê dois cliques diretamente no arquivo `index.html`.
