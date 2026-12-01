<div align="center">
  <img src="assets/icons/logo.png" alt="Logo Ajuda Cidadão" width="120" style="margin-bottom: 2rem;">
  
  # 🏛️ Ajuda Cidadão
  
  **Extensão Acadêmica • Fonsantos Tecnologia • 100% Gratuito e Sem Coleta de Dados**
  
  Biblioteca aberta de modelos, minutas e orientação em linguagem simples. Democratizando o letramento jurídico através de tecnologia client-side e Privacy-by-Design.
</div>

---

## 📸 Visão Geral do Projeto

### Página Inicial
Interface calma e institucional com busca unificada por linguagem natural. O cidadão encontra o documento certo sem precisar conhecer termos jurídicos.

<div align="center">
  <img src="assets/icons/image1.png" alt="Página inicial do portal Ajuda Cidadão em modo paisagem" width="100%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); margin: 1rem 0;">
  <p><em>Home: busca unificada, navegação clara e identidade visual WCAG 2.1 AA</em></p>
</div>

### Compromisso com a Privacidade
Arquitetura 100% client-side. Nenhum dado sensível sai do dispositivo do usuário, garantindo soberania total sobre informações pessoais.

<div align="center">
  <img src="assets/icons/image2.png" alt="Seção de privacidade da página Sobre em modo retrato" width="30%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); margin: 1rem 0;">
  <p><em>Card Privacy-by-Design: transparência técnica e processamento local</em></p>
</div>

---

## 🎯 O Problema que Resolvemos

Muitos cidadãos deixam de ter seus direitos atendidos porque não sabem como redigir um documento formal para protocolar em órgãos públicos ou empresas. O **Ajuda Cidadão** elimina essa barreira ao fornecer modelos prontos e um sistema inteligente que monta o documento para o usuário em tempo real, sem intermediários e sem "juridiquês".

## ✨ Principais Recursos

-   **Motor de Formulário Dinâmico:** O JavaScript lê os campos `[ENTRE COLCHETES]` do JSON e constrói o formulário automaticamente. Zero código repetido para novos documentos.
-   **Máscaras Inteligentes:** Formatação em tempo real de CPF, CNPJ, Datas, Telefones e CEP, com conversão automática para CAIXA ALTA em documentos oficiais.
-   **Impressão Limpa (A4):** Regras de `@media print` dedicadas que ocultam menus, formulários e botões, formatando apenas a folha A4 perfeita para impressão ou PDF.
-   **Mega Menu Categorizado:** Navegação full-width expansível projetada para escalar junto com o acervo de documentos.
-   **Acessibilidade Universal (WCAG 2.1 AA):** Botões nativos de aumento/diminuição de fonte, alto contraste, navegação por teclado completa e semântica HTML5 compatível com leitores de tela.

## 🛡️ Nossos Pilares

1.  **Privacy-by-Design (Privacidade por Princípio):** Sem banco de dados, login ou cookies de rastreamento. O preenchimento ocorre 100% no navegador do usuário (client-side). Seus dados nunca tocam um servidor.
2.  **Linguagem Simples:** Cada documento vem acompanhado de orientações claras sobre "para que serve", "quem tem direito" e "onde entregar".
3.  **Arquitetura Leve (Jamstack):** HTML, CSS e Vanilla JS puro. Carregamento ultrarrápido mesmo em 3G, custo zero de hospedagem e funcionamento offline após primeiro acesso.

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
| :--- | :--- |
| **Frontend** | HTML5 Semântico, CSS3 (Grid/Flexbox/Variables), Vanilla JS |
| **Dados** | JSON Estático (`acervo-minutas.json`) |
| **Ícones** | SVG Inline (zero dependências externas) |
| **Deploy** | GitHub Pages (Site Estático) |
| **Acessibilidade** | ARIA Labels, Foco Visível, Leitor de Tela, Alto Contraste Nativo |

## 📁 Estrutura do Projeto

O projeto segue arquitetura atômica, separando responsabilidades para facilitar manutenção e expansão do acervo:

```text
ajuda-cidadao/
│
├── index.html                  # Home e Busca Rápida
├── biblioteca.html             # Catálogo com Filtros e Categorias
├── documento.html              # Formulário Inteligente + Impressão A4
├── guia-protocolo.html         # Manual de Como Protocolar
├── sobre.html                  # Manifesto Acadêmico e Privacidade
├── Alfa.txt                    # Documentação mestre de continuidade
├── README.md                   # Este arquivo
│
├── /css
│   ├── variaveis.css           # Tokens de cores v1.3 (Cinza Gelo, Ardósia, Cereja)
│   ├── base.css                # Reset e acessibilidade (.sr-only)
│   ├── layout.css              # Grid responsivo e header mobile
│   ├── componentes.css         # Botões, inputs, cards e Mega Menu
│   ├── home.css                # Hero, animações e busca unificada
│   ├── biblioteca.css          # Grid de cards e filtros
│   ├── documento.css           # Layout formulário, folha A4 e @media print
│   └── guia-sobre.css          # Cards institucionais e privacidade
│
├── /js
│   ├── app.js                  # Acessibilidade (A+, A-, Contraste, PCD)
│   ├── menu.js                 # Mega Menu e link ativo
│   ├── home.js                 # Redirecionamento da busca unificada
│   ├── biblioteca.js           # Filtros dinâmicos e renderização
│   ├── mascaras.js             # Formatação e validação de inputs
│   ├── documento.js            # Motor Regex de preenchimento dinâmico
│   └── animacoes.js            # Scroll Reveal (Intersection Observer)
│
├── /data
│   └── acervo-minutas.json     # Base estática: textos, metadados e orientações
│
└── /assets
    ├── /icons                  # Logo, screenshots README e ícones SVG
    └── /modelos-pdf            # (Futuro) PDFs estáticos de referência
