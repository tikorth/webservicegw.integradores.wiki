## Documentação para integradores Guardian Web

Documentação do WebService Guardian Web, detalha cada aspecto das APIs citando as URIs [Documentação](https://drive.google.com/file/d/1SE-AI-Lduje2Nsh3jEFrFOys2IGU5hl5/view?usp=drive_link)

Exemplo de um objeto **JSON que representa um conjunto de abastecimentos/transferências** [abastecimentos.json](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json) [abastecimentos.json]


**Nota ao integrador**

A autenticação só se presta para geração do token,  com vida útil de **10 minutos** e havendo um l**imite de 24 tokens por dia**, sendo esse limite de tokens diferente conforme modalidade de assinatura do cliente. 

A partir de 08/01/2024, a nossa API adotará uma nova política para a publicação de dados de abastecimentos. Após uma consulta inicial por uma aplicação cliente, esses dados de abastecimento não serão mais disponibilizados(por padrão) em consultas subsequentes. Essa mudança foi implementada para atender aos pedidos de clientes que preferem não gerenciar o rastreamento de dados já processados no lado do cliente.