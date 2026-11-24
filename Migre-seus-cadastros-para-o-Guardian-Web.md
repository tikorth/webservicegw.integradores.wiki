O documento referenciado abaixo fornece orientações para a geração de arquivos JSON que permitem ao suporte técnico realizar um **carregamento inicial** de dados para a plataforma Guardian Web.

[Documentação em PDF com modelos dos JSONs necessários](https://guardianweb.com.br/guias/migracao/carga_de_dados.pdf)

Os arquivos JSON podem ser enviados diretamente aos contatos técnicos mencionados no final do documento, via suporte técnico no Brasil ou diretamente para a Stargazer. Uma pré-carga será realizada em um banco de dados de teste e, caso bem-sucedida, será aplicada ao banco de dados final do cliente.

***

Este documento é um guia prático para clientes que desejam migrar suas bases de cadastros para o sistema Guardian Web de forma automatizada. Para garantir uma transição eficiente e sem problemas, é essencial que os cadastros sejam fornecidos no formato JSON. Este formato deve seguir as nomenclaturas e regras específicas detalhadas neste manual.

É importante enfatizar que os dados fornecidos devem estar em conformidade com o padrão JSON, seguindo os exemplos e diretrizes apresentados nas seções subsequentes. As datas devem estar no formato ISO-8601.

Além disso, campos que representem valores decimais devem seguir o padrão internacional, utilizando ponto como separador decimal.

Os arquivos devem ser gerados em UTF-8, com atenção especial aos caracteres especiais. Utilize aspas duplas onde necessário.

Atente-se aos tipos de dados; se enviar campos numéricos ou lógicos entre aspas duplas, o sistema não importará os dados, e os tipos devem ser respeitados estritamente.

### Atenção às regras de estrutura e tipo: siga rigorosamente as regras e tipos de campos..
```
[
    {
        "codigo": 402,        // CAMPOS NUMÉRICOS NÃO DEVEM ESTAR ENTRE ASPAS
        "admissao": "2023-01-12",  // DATAS DEVEM ESTAR NO FORMATO ISO-8601 ENTRE ASPAS DUPLAS
        "nome": "João Paulo", // VALORES DE STRING DEVEM SER GERADOS EM UTF-8
        "inscricao": "AC85S5",
        "ativo": true,        // CAMPOS LÓGICOS (BOOLEAN) DEVEM SER true OU false
        "salario": 1500.50    // CAMPOS NUMÉRICOS COM SEPARADOR DECIMAL DEVEM USAR PONTO
    },
    {
        "codigo": 403,
        "nome": "Aline Martins",
        "inscricao": null,    // PARA VALORES NULOS UTILIZE null
        "ativo": true,
        "salario": 8754.23
    }
]
```

**Mais dúvidas acione nosso suporte aos integradores e TI** : [Canais de suporte ao integrador e TI](https://github.com/tikorth/webservicegw.integradores/wiki/Suporte-para-integrador-(Am%C3%A9rica-do-Sul))