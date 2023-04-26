## Documentação para integradores Guardian Web

Documentação do WebService Guardian Web, detalha cada aspecto das APIs citando as URIs [Documentação](https://github.com/tikorth/webservicegw.integradores/blob/main/WebService_GuardianWeb_Integradores_Abastecimentos_2023_04.pdf)

Integração com o WebService Guardian usando apenas scripts bash, desde a autenticação ao download dos abastecimentos  [Linux bash script](https://github.com/tikorth/webservicegw.integradores/blob/main/WebService%20GuardianWeb%20-%20Exemplo%20usando%20bash.pdf)

Exemplos de autenticação em vias de obter o token JWT nas linguagens C#, Java, JavaScript, PHP, Phyton e HTML5 [Exemplos autenticação](https://github.com/tikorth/webservicegw.integradores/blob/main/WebService%20GuardianWeb%20-%20Exemplos%20autenticacao.pdf)

Exemplo de um objeto **JSON que representa um conjunto de abastecimentos/transferências** [abastecimentos.json](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json) [abastecimentos.json]

Exemplo de autenticação e acesso a **API de abastecimentos através do Postman**, basta importar o exemplo 
[Exemplo no Postman](https://github.com/tikorth/webservicegw.integradores/blob/main/Guardian%20Web%20Apresenta%C3%A7%C3%A3o%20da%20API.json)

**Nota importante ao integrador**

A autenticação só se presta para geração do token,  com vida útil de **10 minutos** e havendo um l**imite de 24 tokens por dia**, sendo esse limite de tokens diferente conforme modalidade de assinatura do cliente. 