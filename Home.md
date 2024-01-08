## Documentação para integradores Guardian Web

Documentação do WebService Guardian Web, detalha cada aspecto das APIs citando as URIs [Documentação](https://drive.google.com/file/d/1koIOcJeGCARaHhCVXDtyfy7IMvso1cYo/view?usp=drive_link)

Exemplo de um objeto **JSON que representa um conjunto de abastecimentos/transferências** [abastecimentos.json](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json) [abastecimentos.json]

Exemplo de autenticação e acesso a **API de abastecimentos através do Postman**, basta importar o exemplo 
[Exemplo no Postman](https://github.com/tikorth/webservicegw.integradores/blob/main/Guardian%20Web%20Apresenta%C3%A7%C3%A3o%20da%20API.json)

**Nota ao integrador**

A autenticação só se presta para geração do token,  com vida útil de **10 minutos** e havendo um l**imite de 24 tokens por dia**, sendo esse limite de tokens diferente conforme modalidade de assinatura do cliente. 