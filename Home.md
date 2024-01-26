## Documentação para integradores Guardian Web

Documentação no formato PDF do WebService Guardian Web, dados para acesso requisição do token de autenticação e acesso a API de abastecimento 

[Documentação em PDF](https://drive.google.com/file/d/1bRw4QIi9_3n3ES0BMiTD6NGTF2Nz0bW6/view?usp=sharing)

Exemplo de um objeto **JSON que representa um conjunto de abastecimentos/transferências** (atenção campos podem variar conforme perfil do cliente) 

[JSON exemplo](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)


**Nota ao integrador**

A autenticação só se presta para geração do token,  com vida útil de **10 minutos** e havendo um l**imite de 24 tokens por dia**, sendo esse limite de tokens diferente conforme modalidade de assinatura do cliente. 

A partir de 08/01/2024, a nossa API adotará uma nova política para a publicação de dados de abastecimentos. Após uma consulta inicial por uma aplicação cliente, esses dados de abastecimento não serão mais disponibilizados(por padrão) em consultas subsequentes. Essa mudança foi implementada para atender aos pedidos de clientes que preferem não gerenciar o rastreamento de dados já processados no lado do cliente.

**Premissas**

Este documento foi elaborado presumindo que o leitor já possui conhecimentos e experiência prática em áreas específicas, incluindo o acesso a APIs REST, manipulação de token JWT, a manipulação de dados no formato JSON e o desenvolvimento de integrações com bancos de dados do lado do cliente

**Referências**

* [O que é um API REST](https://www.redhat.com/pt-br/topics/api/what-is-a-rest-api)

* [Introdução ao JSON](https://www.json.org/json-pt.html)

* [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type)

* [Postman API Plataform](https://www.postman.com/)
