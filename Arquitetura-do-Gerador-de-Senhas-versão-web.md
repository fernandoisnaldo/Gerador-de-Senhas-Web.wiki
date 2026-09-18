Este é um programa simples, sem nenhuma dependência externa que não seja o motor de renderização de um navegador moderno.

A arquitetura do Gerador de Senhas versão web, é composto pelos seguintes componentes:

### Esqueletos de linguagem: (eg:.**pt_BR.html**, **en_US.html**, **zh_CN.html**, etc)

Função: Exibe os botões, textos e inputs necessários para o usuário interagir com o programa, na linguagem indicada pelo nome do documento HTML.

Em caso de falha: A aparência fica correta, mas com aviso de que JavaScript é requerido. (requer **main.js** para a funcionalidade de gerar senhas)

Nota: Quem quiser fornecer tradução, basta pegar um desses **esqueletos de linguagem** e fornecer a própria versão traduzida. O nosso "método de tradução e localização" é basicamente edição de páginas HTML estáticas, e você pode inclusive usar um esqueleto com todas as functions e botões pra criar a própria versão traduzida.

**Nota importante:** Ao adicionar um novo **esqueleto de linguagem**, tanto o **index.html** quanto o **setLang.html** deverão ser editados para que a nova versão traduzida se torne visível ao público.

### index.html: Página de redirecionamento de idioma

Função: Redireciona com JavaScript incorporado para um esqueletos de linguagem.

Em caso de idioma ausente: Redireciona para o esqueleto de linguagem **en_US.html**.

Em caso de falha por não execução de JavaScript: Exibe link para **setLang.html** como conveniência para o SEO, mas também um aviso ao usuário de que JavaScript é requerido

### setLang.html: Menu de idiomas

Função: Exibe uma lista estática de links para os **esqueletos de linguagem**.

Este menu também pode ser acessado a partir dos **esqueletos de linguagem**, como uma conveniência para o usuário.

### main.js: Núcleo do programa de geração de senhas.

Função: Implementa as principais funções lógicas do programa e manipula os esqueletos com linguagem de programação JavaScript.

**main.js** só é usado em **esqueletos de linguagem**.

### style.css Folha de estilo

Função: Implementa decoração estática e algumas ocultações funcionais que depois são manipulados via **main.js**.

**style.css** é usado em **esqueletos de linguagem **e em **setLang.html**


