The document referenced below provides guidance for generating JSON files that **allow technical support to perform an initial data upload** to the Guardian Web platform.

[PDF documentation with models of the required JSON](https://guardianweb.com.br/guias/web/carga_de_dados.pdf)

The JSON files can be sent directly to the technical contacts mentioned at the end of the document, via technical support in Brazil or directly to Stargazer. A pre-load will be done on a test database, and if successful, it will be applied to the client's final database.

***

This document is a practical guide for clients who wish to migrate their registration databases to the Guardian Web system in an automated manner. To ensure an efficient and smooth transition, it is essential that the registrations are provided in the JSON format. This format must follow the nomenclatures and specific rules detailed in this manual.

It is important to emphasize that the data provided must comply with the JSON standard, following the examples and guidelines presented in the subsequent sections. Dates must be in the ISO-8601 format.

Additionally, fields representing decimal values must adhere to the international standard, using a dot as the decimal separator.

Files must be generated in UTF-8 with special attention to special characters. Use double quotes where necessary.

Pay attention to the types of data; if you send numeric or logical fields in double quotes, the system will not import the data, and the data types must be strictly adhered to.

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
