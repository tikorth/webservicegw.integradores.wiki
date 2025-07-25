## Documentação para Integradores Web Guardian (Brasil)

**Documentação**

Documentação em PDF do WebService Guardian Web com dados para solicitação do token de autenticação e acesso à API de abastecimento

[Documentação em PDF PT/BR](https://drive.google.com/file/d/1Xsucu_XSX8c4x0NR3keAeYk2AVFmpEfF/view?usp=drive_link)

**Agente IA de apoio ao integrador (beta)**

Agente IA em fase beta, especializado em temas técnicos sobre o Guardian Web, como integração, segurança e outros tópicos técnicos

[Agente IA em fase beta](https://stargazertechnology.app.n8n.cloud/webhook/14ea2832-874f-417d-9671-6823ce48d1ce/chat)


Documentação em PDF do WebService Guardian Web com dados para solicitação do token de autenticação e acesso à API de abastecimento

[Documentação em PDF PT/BR](https://drive.google.com/file/d/1Xsucu_XSX8c4x0NR3keAeYk2AVFmpEfF/view?usp=drive_link)

**Exemplos JSON/Postman**

Exemplo de um objeto JSON representando um conjunto de abastecimentos/transferências (observe que os campos podem variar de acordo com o perfil do cliente)

[Exemplo JSON](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)

[Coleção exemplo para importar no Postman(autenticação e abastecimentos) ](https://drive.google.com/file/d/1SRqzRzy6Qvi0v-JTvzJC22kFQ604A0jw/view?usp=drive_link)

**Guias os usuários da solução Guardian Web**

[Plataforma de guias Guardian Web](https://guardianweb.com.br/guias/)

**Observação**

A autenticação é usada apenas para geração de tokens, com tempo de vida útil de 10 minutos e limite de 24 tokens por dia. Esse limite de tokens varia de acordo com o tipo de assinatura do cliente. Não esqueça informar o header do content-type junto as requisições.

A partir de 01/2024, nossa API adotará uma nova política para a publicação de dados de abastecimento. Após uma consulta inicial por um aplicativo cliente, esses dados de abastecimento não estarão mais disponíveis (por padrão) em consultas subsequentes. Essa alteração foi implementada para atender às solicitações de clientes que preferem não gerenciar o rastreamento de dados já processados ​​no lado do cliente.

**Premissas**

Este documento foi preparado pressupondo que o leitor já tenha conhecimento e experiência prática em áreas específicas, incluindo acesso a APIs REST, manipulação de tokens JWT, manipulação de dados em formato JSON e desenvolvimento de integrações com bancos de dados do lado do cliente.

<html>
<body>
<!--StartFragment-->
<link href="https://cdn.jsdelivr.net/npm/@n8n/chat/dist/style.css" rel="stylesheet" />
--
<script type="module">
import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/dist/chat.bundle.es.js';
 
 
createChat({
webhookUrl: 'https://stargazertechnology.app.n8n.cloud/webhook/4a42cb0e-2920-4956-a6b3-9c1a31ac0669/chat',
webhookConfig: {
method: 'POST',
headers: {}
},
target: '#n8n-chat',
mode: 'window',
chatInputKey: 'chatInput',
chatSessionKey: 'sessionId',
loadPreviousSession: true,
metadata: {},
showWelcomeScreen: false,
defaultLanguage: 'en',
initialMessages: [
'Olá! 👋',
'Eu sou o Agente 99'
],
i18n: {
en: {
title: 'Agente 99',
subtitle: "Posso te ajudar em qualquer tema.",
footer: '',
getStarted: 'New Conversation',
inputPlaceholder: 'Escreva aqui sua dúvida',
},
},
});
</script>

<!--EndFragment-->
</body>
</html>