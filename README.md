# ♿ Projeto: Auditoria de Acessibilidade (HTML5 & CSS3)

Este projeto foi desenvolvido como parte da disciplina de **Engenharia de Interfaces**. O objetivo principal é aplicar técnicas de acessibilidade web em conformidade com as diretrizes da W3C, garantindo que a interface seja utilizável por todos, independentemente de suas capacidades físicas ou técnicas.

## 📋 Checklist de Auditoria Atendido

Com base nas diretrizes da Aula 04, este projeto implementa:

1.  **Estrutura Semântica:** Uso de tags como `<header>`, `<main>`, `<nav>`, `<section>` e `<footer>`.
2.  **Navegação por Teclado:** Implementação de "Skip Links" e estados de `:focus` visíveis.
3.  **Associação de Label e Campo:** Todos os inputs possuem IDs vinculados corretamente aos seus respectivos labels.
4.  **Validação de Formulários:** Uso de atributos `required`, `pattern` e tipos de input específicos (`email`).
5.  **Mídia Acessível:** Vídeo com controles nativos e suporte a legendas via arquivo `.vtt`.
6.  **Responsividade:** Layout adaptável para dispositivos móveis sem rolagem horizontal (Mobile First).
7.  **Contraste e Legibilidade:** Cores de alto contraste e fontes em tamanhos adequados.

## 🚀 Como Executar o Projeto

Para visualizar o projeto corretamente e garantir que as legendas do vídeo funcionem, siga os passos abaixo:

1.  **Clone ou baixe** este repositório para sua máquina local.
2.  Certifique-se de que os seguintes arquivos estão na mesma pasta:
    * `index.html`
    * `style.css`
    * `legendas_pt.vtt`
    * O arquivo de vídeo (ex: `video.mp4`)
3.  Abra a pasta no **VS Code**.
4.  Instale a extensão **Live Server** (caso não tenha).
5.  Clique com o botão direito no arquivo `index.html` e selecione **"Open with Live Server"**.
    * *Nota: O uso de um servidor local é obrigatório para que o navegador carregue o arquivo de legendas por questões de segurança (CORS).*

## 🛠️ Tecnologias Utilizadas

* **HTML5** (Semântico)
* **CSS3** (Flexbox e Media Queries)
* **WebVTT** (Para legendas de vídeo)

## 🔍 Ferramentas de Teste Recomendadas

Para validar a acessibilidade deste projeto, recomenda-se utilizar:
* **Lighthouse** (Aba nativa do Chrome DevTools)
* **WAVE** (Web Accessibility Evaluation Tool)
* **Leitores de Tela** (NVDA ou VoiceOver)

