## Documentação para Integradores Web Guardian (Brasil)

**Exemplo de autenticação**
```
curl --location 'https://www.guardianweb.online/webservicev1gw/v1/autenticar' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data-raw '{
    "login": "seulogin",
    "senha": "suasenha"
}'
```

**Exemplo de retorno de token**
```
{
    "dados": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cC..."
    },
    "erros": []
}
```
**Exemplo de acesso aos dados de abastecimento**
```
curl --location 'https://www.guardianweb.online/webservicev1gw/v2/listar/abastecimentos?dataIni=2025-08-01&dataFim=2025-08-07&referencia=data_abast&allData=false' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer seutoken' \
--header 'Accept: application/json'
```

**Documentação**

Documentação em PDF do WebService Guardian Web com dados para solicitação do token de autenticação e acesso à API de abastecimento

[Documentação em PDF PT/BR](https://drive.google.com/file/d/1Xsucu_XSX8c4x0NR3keAeYk2AVFmpEfF/view?usp=drive_link)

**Agente IA de apoio ao integrador**

Agente IA, especializado em temas técnicos sobre o Guardian Web, como integração, segurança e outros tópicos técnicos

[Agente IA Web](https://stargazertechnology.app.n8n.cloud/webhook/4be2e2e8-dc5d-4248-a384-3a6eceeddc69/chat)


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
