# Panther Studio — Landing Pages e Sites Profissionais

Projeto web desenvolvido para a **Panther Studio**, voltado à apresentação de serviços de criação de *Landing Pages* de alta conversão, *sites* institucionais e otimização web para pequenos negócios, comércios locais e profissionais liberais.

## Visão Geral do Projeto

O projeto consiste em uma aplicação web em página única (`index.html`) com identidade visual em modo escuro (*dark mode*), grade tecnológica sutil, detalhes em ciano e azul, logotipo vetorial em SVG e foco em conversão direta para o WhatsApp[cite: 2].

### Principais Funcionalidades Implementadas
* **Navbar fixa e menu mobile:** navegação por âncoras (*Serviços*, *Por que ter um site?*, *Modelos*, *Como Funciona*, *Sobre*), botão de orçamento rápido e menu responsivo para telas menores[cite: 2].
* **Seção Hero:** apresentação da proposta de valor, selos de destaque (*100% Adaptado p/ Celular*, *Direto*, *Rápido*) e *mockup* ilustrativo de navegador[cite: 2].
* **Catálogo de Serviços:** cards detalhando *Landing Pages de Alta Conversão*, *Sites Institucionais Completos* e *Otimização, Mobile & Publicação*[cite: 2].
* **Seção de Diferenciais:** comparativo estratégico sobre ter um site próprio além das redes sociais (*Vendedor 24 Horas*, *Autoridade no Google*, *Velocidade Extrema*, *Direto no WhatsApp*)[cite: 2].
* **Vitrine de Modelos com Filtro:** filtragem por categoria (*Todos*, *Saúde & Estética*, *Comércio Local*, *Serviços & Consultoria*) e modal interativo com detalhes de cada modelo e link direto para WhatsApp[cite: 2].
* **Processo de Criação (4 passos):** explicação do fluxo de trabalho do briefing até a publicação[cite: 2].
* **Sobre & Formulário Gerador de WhatsApp:** apresentação do autor (**Pedro Dutra**) e formulário que monta uma mensagem personalizada com nome, empresa e tipo de projeto para abrir o WhatsApp[cite: 2].
* **Animações de rolagem (`reveal`) e botão flutuante do WhatsApp:** feedback visual suave durante a navegação[cite: 2].

## Tecnologias e Recursos Utilizados

* **HTML5:** estrutura semântica da página e metadados (`meta description`, `viewport`, `scroll-smooth`)[cite: 2].
* **CSS3:** estilos customizados (`glassmorphism`, gradiente em texto, grade de fundo, animação de pulso e transições de entrada)[cite: 2].
* **Tailwind CSS (via CDN):** estilização utilitária, responsividade e configuração de paleta personalizada (`dark`, `brand`) e sombras[cite: 2].
* **JavaScript (Vanilla JS):** controle do menu mobile, rolagem suave compensando o cabeçalho fixo, filtro de modelos, abertura/fechamento de modal (com suporte a `ESC` e clique fora), geração dinâmica de URL do WhatsApp e animação `reveal` ao rolar[cite: 2].
* **Google Fonts:** tipografias `Inter` e `Plus Jakarta Sans`[cite: 2].
* **SVG Inline:** logotipo circular da pantera negra e ícones da interface[cite: 2].

## Como Executar ou Visualizar

1. Baixe ou clone este repositório para o seu computador.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (ou utilize a extensão *Live Server* no VS Code para recarregamento automático).
3. Como o projeto utiliza Tailwind CSS e fontes via CDN, é necessária conexão com a internet para carregar os estilos externos (há *fallbacks* configurados para imagens caso falhem)[cite: 2].

## O Que Posso Fazer e Expandir Neste Projeto (Tipos de Código e Evoluções)

Por ser um projeto modular e escalável, ele pode evoluir em diferentes frentes técnicas e comerciais:

### 1. Personalização Rápida (HTML / CSS / JS)
* **Dados de contato e marca:** atualizar número do WhatsApp, cidade/região, textos, cores, logos de clientes e imagens dos modelos.
* **Novos modelos e categorias:** adicionar novos objetos ao array `projectsData` no `<script>` e novos botões em `#portfolio-filters` para atender outros nichos.
* **Seções adicionais:** incluir FAQ (perguntas frequentes), tabela comparativa de planos/pacotes, depoimentos em carrossel ou políticas de privacidade.

### 2. Separação em Arquitetura de Arquivos (Boas Práticas Front-End)
* Extrair o `<style>` para um arquivo `css/styles.css` e o `<script>` para `js/main.js` à medida que o código crescer.
* Adicionar arquivos de SEO e indexação, como `robots.txt`, `sitemap.xml` e *Open Graph tags* (`og:title`, `og:description`, `og:image`) para melhorar a prévia ao compartilhar links no WhatsApp e LinkedIn.

### 3. Funcionalidades Extras com JavaScript / APIs
* Validação avançada de formulários, máscaras de telefone ou envio de *leads* para serviços como *Formspree*, *Web3Forms* ou planilhas/CRM.
* Integração com mapas interativos (como *Leaflet* ou *Google Maps Embed*) e rastreamento de cliques em botões de conversão.

### 4. Evolução para Frameworks ou Back-End (Opcional)
* **Front-end componentizado:** migrar componentes reutilizáveis (cards, modais, seções) para **React**, **Vue** ou **Astro**, ou compilar o Tailwind via **Node.js / npm** para produção.
* **Back-end / Banco de Dados:** caso o projeto precise de painel administrativo, cadastro de orçamentos ou área de clientes, integrar com **Python (Flask/Django)**, **Node.js**, **Java** ou bancos relacionais (**SQLite / MySQL / PostgreSQL**).

## Autor

**Pedro Henrique Dutra Gama**  
Estudante de Técnico em Desenvolvimento de Sistemas e criador da **Panther Studio**[cite: 1, 2].
* **Localização:** Paulista / Recife — PE, Brasil[cite: 1, 2]
* **E-mail:** Pdutra488@gmail.com[cite: 1]