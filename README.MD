# SOBRE O PROJETO

Este projeto consiste na Landing Page de uma agência de design digital denominada Agência Criativa Web. O foco principal desta etapa foi a refatoração do código CSS, aplicando conceitos avançados de arquitetura de software para front-end, garantindo que a interface seja moderna, performática e de fácil manutenção.

O projeto utiliza uma estrutura baseada em componentes, com foco total em Design Responsivo e na organização lógica dos estilos.

## OBJETIVO:
- Refatorar o código CSS do projeto “Agência Criativa Web”, aplicando os conceitos aprendidos neste módulo. O foco é organizar e padronizar o CSS, garantindo um código mais sustentável, reutilizável e fácil de manter.

- A transição do código original para esta versão focou em:
    - Padronização BEM (Block, Element, Modifier): Aplicação da metodologia para evitar conflitos de escopo e tornar o HTML/CSS mais legível;
    - Redução de Redundância: Eliminação de estilos repetitivos através de classes utilitárias e componentes reutilizáveis (como a classe .button);
    - Modularização: Separação clara entre estilos globais, componentes de interface e seções específicas;
    - Otimização da Especificidade: Substituição de seletores genéricos por classes bem definidas, facilitando futuras manutenções;

## Arquivos obrigatórios:
- INDEX.HTML: Estrutura semântica da aplicação;
- ESTILOS.CSS: Estilização completa, uso de Media Queries e variáveis de layout.

## Funcionalidades exigidas:
- Revisão e Organização do CSS:
    - Utilizar o código da Tarefa M11 - Agência Criativa Web como base para a refatoração;
    - Remover estilos redundantes ou repetitivos;
    - Garantir que todas as regras estejam bem organizadas;
    - Aplicar boas práticas de nomenclatura seguindo a metodologia BEM (Block, Element, Modifier) para facilitar a leitura e manutenção do código.

- Refatoração e Melhorias:
    - Melhorar a hierarquia e modularização:
        - Criar classes reutilizáveis para evitar repetições;
        - Separar estilos gerais, de componentes e específicos por seções.

    - Substituir seletores genéricos por classes bem definidas;
        - Evitar seletores de ID e seletores profundos que dificultam a manutenção;
        - Usar classes BEM (.bloco__elemento--modificador).
    
    - Reduzir a especificidade do CSS:
        - Garantir que o CSS esteja organizado de forma lógica e clara;
        - Evitar seletores muito específicos para facilitar a reutilização dos estilos.

    - Funcionalidade e Responsividade:
        - Garantir que o layout da Agência Criativa Web continue totalmente responsivo.

### Tecnologias utilizadas:
- HTML5 Semântico: Estruturação focada em acessibilidade e SEO;
- CSS3 Moderno:
    - CSS Grid: Utilizado para a malha de serviços e o layout do formulário;
    - Flexbox: Aplicado no alinhamento de menus, heros e cards;
    - Unidades Relativas: Uso de rem, vh, vw e % para flexibilidade total;
- JavaScript (Vanilla): Lógica para o botão Scroll-to-Top e alteração dinâmica do cabeçalho (Sticky Header);
- Swiper JS: Biblioteca utilizada para o carrossel interativo na seção de depoimentos;
- Font Awesome: Ícones vetoriais para informações de contato e navegação.

### Estrutura do Código:
Conforme os requisitos de refatoração, o projeto está organizado da seguinte forma:
1. Organização do CSS (estilos.css) - O arquivo de estilos está dividido em regiões lógicas:
    - Reset e Globais: Configurações base de box-sizing, fontes e comportamento de scrol;
    - Componentes: Classes como .button que podem ser usadas em qualquer parte do site;
    - Seções (Layout): Estilos específicos para .hero, .services, .depoiments e .contact;
    - Animações: Efeitos de hover, transições de escala e estados de foco;
    - Media Queries: Camada de responsividade dividida por breakpoints (1440px, 1024px, 768px, 425px).

2. Estrutura HTML (index.html):
    - Header Duplo: Implementação de um menu específico para Desktop e um menu lateral (Sidebar) para Mobile via checkbox hack;
    - Seção Hero: Uso de srcset para entrega de imagens otimizadas de acordo com a resolução da tela;
    - rmulário: Estruturado com CSS Grid para garantir alinhamento perfeito dos campos em qualquer dispositivo.

### Funcionalidades Principais:
- Design Mobile-First: O layout foi pensado para se adaptar desde smartphones pequenos até monitores UltraWide;
- Sticky Glassmorphism Header: O menu principal altera sua aparência (cor e sombra) ao realizar o scroll da página;
- Carrossel Dinâmico: Seção de depoimentos com suporte a gestos de deslize e navegação por setas;
- Menu Hambúrguer Nativo: Navegação mobile funcional sem a necessidade de bibliotecas pesadas de terceiros;
- Feedback Visual: Todos os elementos interativos possuem transições suaves (transition: all 0.3s ease-in-out).

### Como visualizar o projeto:
- Faça o download ou clone este repositório;
- Certifique-se de que a estrutura de pastas contenha o diretório img/ com as imagens necessárias;
- Abra o arquivo index.html em qualquer navegador moderno.