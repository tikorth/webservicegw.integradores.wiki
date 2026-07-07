<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação para Integradores Guardian Web — Brasil</h1><p>Este repositório reúne informações técnicas, exemplos de requisição e materiais de apoio para integradores que desejam consumir dados do <strong>Guardian Web</strong> por meio de API REST.</p><p>A documentação contempla o processo de autenticação, obtenção de token, consulta de abastecimentos e orientações importantes sobre o comportamento da API.</p><hr><h2>Visão geral</h2><p>A API do Guardian Web permite que sistemas externos consultem dados operacionais, como registros de abastecimentos e transferências, respeitando as permissões, configurações e regras comerciais aplicáveis a cada cliente.</p><p>Este material foi preparado para integradores com conhecimento prévio em:</p><ul><li><p>consumo de APIs REST;</p></li><li><p>autenticação com tokens JWT;</p></li><li><p>manipulação de dados em formato JSON;</p></li><li><p>integração entre sistemas;</p></li><li><p>armazenamento e tratamento de dados no ambiente do cliente.</p></li></ul><hr><h2>Autenticação</h2><p>Para consumir os endpoints protegidos da API, primeiro é necessário realizar a autenticação e obter um token de acesso.</p><h3>Endpoint de autenticação</h3><pre><code class="language-bash">curl --location 'https://www.guardianweb.online/webservicev1gw/v1/autenticar' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data-raw '{
    "login": "seulogin",
    "senha": "suasenha"
}'
</code></pre><h3>Exemplo de retorno</h3><pre><code class="language-json">{
    "dados": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cC..."
    },
    "erros": []
}
</code></pre><p>O token retornado deve ser utilizado nas chamadas subsequentes por meio do header <code inline="">Authorization</code>, no formato <code inline="">Bearer</code>.</p><hr><h2>Consulta de abastecimentos</h2><p>Após obter o token de autenticação, é possível consultar os dados de abastecimento conforme os filtros disponíveis no endpoint.</p><h3>Exemplo de requisição</h3><pre><code class="language-bash">curl --location 'https://www.guardianweb.online/webservicev1gw/v2/listar/abastecimentos?dataIni=2025-08-01&amp;dataFim=2025-08-07&amp;referencia=data_abast&amp;allData=false' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer seutoken' \
--header 'Accept: application/json'
</code></pre><h3>Parâmetros utilizados no exemplo</h3>
Parâmetro | Descrição
-- | --
dataIni | Data inicial da consulta.
dataFim | Data final da consulta.
referencia | Campo de referência utilizado para filtragem da data.
allData | Define se a consulta deve considerar todos os dados disponíveis, conforme regra do endpoint e perfil do cliente.

<h3>Exemplo de resposta JSON</h3><p>Um exemplo de objeto JSON representando um conjunto de abastecimentos e transferências está disponível no link abaixo:</p><p><a href="https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json">Exemplo JSON de abastecimentos</a></p><blockquote><p>Observação: os campos retornados podem variar de acordo com o perfil, configuração e permissões do cliente.</p></blockquote><hr><h2>Documentação técnica em PDF</h2><p>A documentação completa do WebService Guardian Web, contendo detalhes sobre autenticação, geração de token e acesso à API de abastecimentos, está disponível em:</p><p><a href="https://drive.google.com/file/d/1H7DeHKfH3J7JFLWg7ENkCRm9AjrzC5s3/view?usp=sharing">Documentação em PDF — PT/BR</a></p><hr><h2>Guardian IA — Agente de apoio ao integrador</h2><p>O <strong>Guardian IA</strong> é um agente de apoio especializado em temas técnicos relacionados ao Guardian Web, incluindo integração, segurança, autenticação e outros tópicos técnicos.</p><p><a href="https://stargazertechnology.app.n8n.cloud/webhook/4be2e2e8-dc5d-4248-a384-3a6eceeddc69/chat">Acessar Guardian IA</a></p><hr><h2>Guias para usuários do Guardian Web</h2><p>Além da documentação para integradores, também está disponível uma plataforma com guias voltados aos usuários finais da solução Guardian Web, organizados por tema.</p><p><a href="https://guardianweb.com.br/guias/">Acessar plataforma de guias Guardian Web</a></p><hr><h2>Observações importantes</h2><h3>Token de autenticação</h3><p>A autenticação é utilizada exclusivamente para geração de tokens de acesso.</p><p>Por padrão:</p><ul><li><p>o token possui tempo de vida útil de <strong>55 minutos</strong>;</p></li><li><p>há limite de <strong>24 tokens por dia</strong>;</p></li><li><p>esse limite pode variar conforme o tipo de assinatura do cliente.</p></li></ul><p>Em todas as requisições, informe corretamente os headers necessários, especialmente:</p><pre><code class="language-http">Content-Type: application/json
Accept: application/json
Authorization: Bearer seutoken
</code></pre><hr><h2>Política de publicação dos dados de abastecimento</h2><p>A partir de <strong>01/2024</strong>, a API passou a adotar uma nova política para publicação de dados de abastecimento.</p><p>Após uma consulta inicial realizada por um aplicativo cliente, os registros de abastecimento retornados poderão não estar mais disponíveis, por padrão, em consultas subsequentes.</p><p>Essa alteração foi implementada para atender clientes que preferem não gerenciar, no lado do sistema integrador, o controle de quais registros já foram processados.</p><p>Dessa forma, recomenda-se que o sistema cliente trate adequadamente os dados recebidos no momento da consulta, armazenando as informações necessárias para auditoria, rastreabilidade e processamento posterior.</p><hr><h2>Premissas para integração</h2><p>Este documento pressupõe que o integrador possua experiência prática com APIs REST e integração entre sistemas.</p><p>Também é recomendado que o integrador avalie previamente:</p><ul><li><p>periodicidade das consultas;</p></li><li><p>regras de armazenamento dos dados recebidos;</p></li><li><p>tratamento de erros;</p></li><li><p>renovação de tokens;</p></li><li><p>controle de dados já processados;</p></li><li><p>logs de integração;</p></li><li><p>estratégia de contingência em caso de indisponibilidade;</p></li><li><p>mecanismo de relacionamento entre identificadores dos sistemas integrados.</p></li></ul><hr><h2>Uso do conceito de “de/para”</h2><p>O conceito de <strong>de/para</strong> é amplamente utilizado em integrações de sistemas para representar a relação entre dados equivalentes existentes em ambientes diferentes.</p><p>Ele funciona como uma camada de tradução ou correspondência entre informações que possuem estruturas, regras ou identificadores distintos.</p><p>Em cenários de integração, é comum que cada sistema possua sua própria lógica de identificação dos registros. Por exemplo, um sistema interno pode identificar um cliente pelo código <code inline="">12345</code>, enquanto o sistema parceiro pode utilizar o identificador <code inline="">A-9987</code>.</p><p>Embora ambos representem a mesma entidade, os códigos não são necessariamente compatíveis entre si. Nesse contexto, pode ser necessário criar um identificador adicional, específico para a integração.</p><p>O objetivo desse identificador adicional é permitir que os sistemas mantenham o vínculo entre os registros sem alterar as chaves originais de cada ambiente. Assim, preserva-se a autonomia de cada sistema e reduz-se o impacto de mudanças internas.</p><p>O cliente, parceiro ou integrador deve considerar previamente a possível necessidade de um mecanismo de <strong>de/para</strong> durante o planejamento da integração. Essa necessidade não deve ser tratada como exceção, mas como parte natural do processo de integração entre sistemas distintos.</p><p>Em termos arquiteturais, esse mecanismo atua como uma camada de desacoplamento entre os sistemas integrados, proporcionando:</p><ul><li><p>maior flexibilidade;</p></li><li><p>manutenção simplificada;</p></li><li><p>rastreabilidade dos dados;</p></li><li><p>consistência entre ambientes;</p></li><li><p>menor dependência entre estruturas internas;</p></li><li><p>maior estabilidade operacional.</p></li></ul><hr><h2>Boas práticas recomendadas</h2><p>Para uma integração mais segura e estável, recomenda-se:</p><ul><li><p>armazenar os dados recebidos no momento da consulta;</p></li><li><p>registrar logs das requisições e respostas relevantes;</p></li><li><p>controlar falhas de autenticação e expiração de token;</p></li><li><p>evitar geração excessiva de tokens;</p></li><li><p>tratar respostas de erro de forma estruturada;</p></li><li><p>validar campos obrigatórios antes do processamento;</p></li><li><p>considerar diferenças de identificadores entre os sistemas;</p></li><li><p>implementar mecanismos de reprocessamento quando necessário;</p></li><li><p>proteger credenciais e tokens de acesso;</p></li><li><p>não expor tokens em logs públicos, URLs ou telas de usuário.</p></li></ul><hr><h2>Suporte e informações adicionais</h2><p>Em caso de dúvidas técnicas sobre integração, autenticação, segurança ou comportamento da API, utilize os canais de apoio disponibilizados pela equipe Guardian Web.</p></body></html><!--EndFragment-->
</body>
</html># Documentação para Integradores Web Guardian — Brasil

Este repositório reúne informações técnicas, exemplos de requisição e materiais de apoio para integradores que desejam consumir dados do **Guardian Web** por meio de API REST.

A documentação contempla o processo de autenticação, obtenção de token, consulta de abastecimentos e orientações importantes sobre o comportamento da API.

---

## Visão geral

A API do Guardian Web permite que sistemas externos consultem dados operacionais, como registros de abastecimentos e transferências, respeitando as permissões, configurações e regras comerciais aplicáveis a cada cliente.

Este material foi preparado para integradores com conhecimento prévio em:

* consumo de APIs REST;
* autenticação com tokens JWT;
* manipulação de dados em formato JSON;
* integração entre sistemas;
* armazenamento e tratamento de dados no ambiente do cliente.

---

## Autenticação

Para consumir os endpoints protegidos da API, primeiro é necessário realizar a autenticação e obter um token de acesso.

### Endpoint de autenticação

```bash
curl --location 'https://www.guardianweb.online/webservicev1gw/v1/autenticar' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data-raw '{
    "login": "seulogin",
    "senha": "suasenha"
}'
```

### Exemplo de retorno

```json
{
    "dados": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cC..."
    },
    "erros": []
}
```

O token retornado deve ser utilizado nas chamadas subsequentes por meio do header `Authorization`, no formato `Bearer`.

---

## Consulta de abastecimentos

Após obter o token de autenticação, é possível consultar os dados de abastecimento conforme os filtros disponíveis no endpoint.

### Exemplo de requisição

```bash
curl --location 'https://www.guardianweb.online/webservicev1gw/v2/listar/abastecimentos?dataIni=2025-08-01&dataFim=2025-08-07&referencia=data_abast&allData=false' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer seutoken' \
--header 'Accept: application/json'
```

### Parâmetros utilizados no exemplo

| Parâmetro    | Descrição                                                                                                        |
| ------------ | ---------------------------------------------------------------------------------------------------------------- |
| `dataIni`    | Data inicial da consulta.                                                                                        |
| `dataFim`    | Data final da consulta.                                                                                          |
| `referencia` | Campo de referência utilizado para filtragem da data.                                                            |
| `allData`    | Define se a consulta deve considerar todos os dados disponíveis, conforme regra do endpoint e perfil do cliente. |

### Exemplo de resposta JSON

Um exemplo de objeto JSON representando um conjunto de abastecimentos e transferências está disponível no link abaixo:

[[Exemplo JSON de abastecimentos](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)

> Observação: os campos retornados podem variar de acordo com o perfil, configuração e permissões do cliente.

---

## Documentação técnica em PDF

A documentação completa do WebService Guardian Web, contendo detalhes sobre autenticação, geração de token e acesso à API de abastecimentos, está disponível em:

[[Documentação em PDF — PT/BR](https://drive.google.com/file/d/1H7DeHKfH3J7JFLWg7ENkCRm9AjrzC5s3/view?usp=sharing)](https://drive.google.com/file/d/1H7DeHKfH3J7JFLWg7ENkCRm9AjrzC5s3/view?usp=sharing)

---

## Guardian IA — Agente de apoio ao integrador

O **Guardian IA** é um agente de apoio especializado em temas técnicos relacionados ao Guardian Web, incluindo integração, segurança, autenticação e outros tópicos técnicos.

[[Acessar Guardian IA](https://stargazertechnology.app.n8n.cloud/webhook/4be2e2e8-dc5d-4248-a384-3a6eceeddc69/chat)](https://stargazertechnology.app.n8n.cloud/webhook/4be2e2e8-dc5d-4248-a384-3a6eceeddc69/chat)

---

## Guias para usuários do Guardian Web

Além da documentação para integradores, também está disponível uma plataforma com guias voltados aos usuários finais da solução Guardian Web, organizados por tema.

[[Acessar plataforma de guias Guardian Web](https://guardianweb.com.br/guias/)](https://guardianweb.com.br/guias/)

---

## Observações importantes

### Token de autenticação

A autenticação é utilizada exclusivamente para geração de tokens de acesso.

Por padrão:

* o token possui tempo de vida útil de **55 minutos**;
* há limite de **24 tokens por dia**;
* esse limite pode variar conforme o tipo de assinatura do cliente.

Em todas as requisições, informe corretamente os headers necessários, especialmente:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer seutoken
```

---

## Política de publicação dos dados de abastecimento

A partir de **01/2024**, a API passou a adotar uma nova política para publicação de dados de abastecimento.

Após uma consulta inicial realizada por um aplicativo cliente, os registros de abastecimento retornados poderão não estar mais disponíveis, por padrão, em consultas subsequentes.

Essa alteração foi implementada para atender clientes que preferem não gerenciar, no lado do sistema integrador, o controle de quais registros já foram processados.

Dessa forma, recomenda-se que o sistema cliente trate adequadamente os dados recebidos no momento da consulta, armazenando as informações necessárias para auditoria, rastreabilidade e processamento posterior.

---

## Premissas para integração

Este documento pressupõe que o integrador possua experiência prática com APIs REST e integração entre sistemas.

Também é recomendado que o integrador avalie previamente:

* periodicidade das consultas;
* regras de armazenamento dos dados recebidos;
* tratamento de erros;
* renovação de tokens;
* controle de dados já processados;
* logs de integração;
* estratégia de contingência em caso de indisponibilidade;
* mecanismo de relacionamento entre identificadores dos sistemas integrados.

---

## Uso do conceito de “de/para”

O conceito de **de/para** é amplamente utilizado em integrações de sistemas para representar a relação entre dados equivalentes existentes em ambientes diferentes.

Ele funciona como uma camada de tradução ou correspondência entre informações que possuem estruturas, regras ou identificadores distintos.

Em cenários de integração, é comum que cada sistema possua sua própria lógica de identificação dos registros. Por exemplo, um sistema interno pode identificar um cliente pelo código `12345`, enquanto o sistema parceiro pode utilizar o identificador `A-9987`.

Embora ambos representem a mesma entidade, os códigos não são necessariamente compatíveis entre si. Nesse contexto, pode ser necessário criar um identificador adicional, específico para a integração.

O objetivo desse identificador adicional é permitir que os sistemas mantenham o vínculo entre os registros sem alterar as chaves originais de cada ambiente. Assim, preserva-se a autonomia de cada sistema e reduz-se o impacto de mudanças internas.

O cliente, parceiro ou integrador deve considerar previamente a possível necessidade de um mecanismo de **de/para** durante o planejamento da integração. Essa necessidade não deve ser tratada como exceção, mas como parte natural do processo de integração entre sistemas distintos.

Em termos arquiteturais, esse mecanismo atua como uma camada de desacoplamento entre os sistemas integrados, proporcionando:

* maior flexibilidade;
* manutenção simplificada;
* rastreabilidade dos dados;
* consistência entre ambientes;
* menor dependência entre estruturas internas;
* maior estabilidade operacional.

---

## Boas práticas recomendadas

Para uma integração mais segura e estável, recomenda-se:

* armazenar os dados recebidos no momento da consulta;
* registrar logs das requisições e respostas relevantes;
* controlar falhas de autenticação e expiração de token;
* evitar geração excessiva de tokens;
* tratar respostas de erro de forma estruturada;
* validar campos obrigatórios antes do processamento;
* considerar diferenças de identificadores entre os sistemas;
* implementar mecanismos de reprocessamento quando necessário;
* proteger credenciais e tokens de acesso;
* não expor tokens em logs públicos, URLs ou telas de usuário.

---

## Suporte e informações adicionais

Em caso de dúvidas técnicas sobre integração, autenticação, segurança ou comportamento da API, utilize os canais de apoio disponibilizados pela equipe Guardian Web.