The document referenced below provides guidance for generating JSON files that **allow technical support to perform an initial data upload** to the Guardian Web platform.

[PDF documentation with models of the required JSON](https://drive.google.com/file/d/1bRw4QIi9_3n3ES0BMiTD6NGTF2Nz0bW6/view?usp=drive_link)

The JSON files can be sent directly to the technical contacts mentioned at the end of the document, via technical support in Brazil or directly to Stargazer. A pre-load will be done on a test database, and if successful, it will be applied to the client's final database.

***

This document is a practical guide for clients who wish to migrate their registration databases to the Guardian Web system in an automated manner. To ensure an efficient and smooth transition, it is essential that the registrations are provided in the JSON format. This format must follow the nomenclatures and specific rules detailed in this manual.

It is important to emphasize that the data provided must comply with the JSON standard, following the examples and guidelines presented in the subsequent sections. Dates must be in the ISO-8601 format.

Additionally, fields representing decimal values must adhere to the international standard, using a dot as the decimal separator.

Files must be generated in UTF-8 with special attention to special characters. Use double quotes where necessary.

Pay attention to the types of data; if you send numeric or logical fields in double quotes, the system will not import the data, and the data types must be strictly adhered to.

### Pay attention to structure and type rules, strictly adhere to the rules and field types..

`[`

        `{`

            `"codigo": 402,` **NUMERIC FIELDS SHOULD NOT BE ENCLOSED IN QUOTES**

            `"admissao": "2023-01-12",`  **DATES MUST BE IN ISO-8601 FORMAT ENCLOSED IN DOUBLE QUOTES**

           ` "nome": "João Paulo", `     **STRING VALUES MUST BE GENERATED IN UTF-8**

            `"inscricao": "AC85S5",`

            `"ativo": true, `            **LOGICAL (BOOLEAN) FIELDS MUST BE true OR false**

            `"salario": 1500.50	`       **NUMERIC FIELDS WITH DECIMAL SEPARATOR MUST BE A DOT**

       ` },`

        `{`

            `"codigo": 403,`

           ` "nome": "Aline Martins",`

            `"inscricao": null,`         **IF IT IS NECESSARY TO EXPRESS A NULL VALUE USE null**

            `"ativo": true,`

            `"salario": 8754.23`	

        `}`

`]`