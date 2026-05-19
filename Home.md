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

Exemplo de um objeto JSON representando um conjunto de abastecimentos/transferências (observe que os campos podem variar de acordo com o perfil do cliente) : [Exemplo JSON](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)

**Documentação**

Documentação em PDF do WebService Guardian Web com dados para solicitação do token de autenticação e acesso à API de abastecimento : [Documentação em PDF PT/BR](https://drive.google.com/file/d/1H7DeHKfH3J7JFLWg7ENkCRm9AjrzC5s3/view?usp=sharing)

**Guardian IA - Agente de apoio ao integrador**

Guardian IA, especializado em temas técnicos sobre o Guardian Web, como integração, segurança e outros tópicos técnicos : [Guardian IA](https://stargazertechnology.app.n8n.cloud/webhook/4be2e2e8-dc5d-4248-a384-3a6eceeddc69/chat)

**Guias os usuários da solução Guardian Web**

Fornece ampla documentação para o usuário final, com guias separados por tema : [Plataforma de guias Guardian Web](https://guardianweb.com.br/guias/)

**Observação**

A autenticação é usada apenas para geração de tokens, com tempo de vida útil de 55 minutos e limite de 24 tokens por dia. Esse limite de tokens varia de acordo com o tipo de assinatura do cliente. Não esqueça informar o header do content-type junto as requisições.

A partir de 01/2024, nossa API adotará uma nova política para a publicação de dados de abastecimento. Após uma consulta inicial por um aplicativo cliente, esses dados de abastecimento não estarão mais disponíveis (por padrão) em consultas subsequentes. Essa alteração foi implementada para atender às solicitações de clientes que preferem não gerenciar o rastreamento de dados já processados ​​no lado do cliente.

**Premissas**

Este documento foi preparado pressupondo que o leitor já tenha conhecimento e experiência prática em áreas específicas, incluindo acesso a APIs REST, manipulação de tokens JWT, manipulação de dados em formato JSON e desenvolvimento de integrações com bancos de dados do lado do cliente.

**Uso do “de para”**

	O conceito de “de/para” é amplamente utilizado em integrações de sistemas para representar a relação entre dados de dois ambientes diferentes. Ele funciona como uma camada de tradução ou correspondência entre informações que possuem estruturas, regras ou identificadores distintos.

	Em cenários de integração, é comum que cada sistema possua sua própria lógica de identificação dos registros. Por exemplo, um sistema interno pode identificar um cliente pelo código 12345, enquanto o sistema parceiro utiliza o identificador A-9987. Embora ambos representem a mesma entidade, os códigos não são compatíveis entre si. Nesse contexto, surge a necessidade de criar um segundo identificador, específico para a integração.

	O objetivo desse identificador adicional é permitir que os sistemas consigam manter o vínculo entre os registros sem alterar as chaves originais de cada ambiente. Assim, preserva-se a autonomia de cada sistema e reduz-se o impacto de mudanças internas.

	É importante destacar que o cliente, parceiro ou integrador deve considerar previamente a possibilidade de necessidade de um mecanismo de “de/para” durante o planejamento da integração. Essa necessidade não deve ser tratada como exceção, mas sim como parte natural do processo de integração entre sistemas distintos. Em muitos cenários, a existência de identificadores diferentes entre as plataformas é inevitável, tornando necessária a criação de uma camada de correspondência para garantir consistência, rastreabilidade e sincronização correta dos dados.

	Em termos arquiteturais, esse mecanismo funciona como uma camada de desacoplamento entre os sistemas integrados, garantindo maior flexibilidade, manutenção simplificada e estabilidade operacional.
