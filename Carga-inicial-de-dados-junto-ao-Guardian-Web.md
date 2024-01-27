O documento abaixo citado contém orientações para geração dos arquivos JSON que **permite ao apoio técnico realizar uma carga inicial** de dados cadastrais junto a plataforma Guardian Web.

[Documentação em PDF com modelos dos JSON requeridos](https://drive.google.com/file/d/1bRw4QIi9_3n3ES0BMiTD6NGTF2Nz0bW6/view?usp=drive_link)

Os arquivos JSON podem ser enviados direto aos contatos técnicos citados ao final do documento, via suporte técnico no Brasil ou direto para a Stargazer. Será feita uma pré-carga em uma base de dados de testes e havendo sucesso essa será feita na base final do cliente.


***

Este documento é um guia prático para clientes que desejam realizar a migração de suas bases de dados cadastrais para o sistema Guardian Web de maneira automatizada. Para assegurar uma transição eficiente e sem contratempos, é essencial que os cadastros sejam fornecidos no formato JSON. Este formato deve seguir as nomenclaturas e as regras específicas detalhadas neste manual.

É importante ressaltar que os dados fornecidos precisam estar em conformidade com o padrão JSON, seguindo os exemplos e orientações apresentados nas seções subsequentes. As datas devem estar no formato ISO-8601. 
	
Adicionalmente, os campos que representam valores decimais devem aderir ao padrão internacional, utilizando o ponto como separador decimal.

Os arquivos devem ser gerados em UTF-8 com especial atenção aos caracteres especiais. Use aspas duplas onde for necessário.

Atenção aos tipos dos dados, caso envie campos numéricos ou lógicos entre aspas duplas o sistema não vai importar os dados, o tipo dos dados devem ser rigorosamente respeitados.

### Atenção as regras de estrutura e tipos, respeite rigorosamente as regras e tipos dos campos.

`[`

        `{`

            `"codigo": 402,` **CAMPOS NUMÉRICOS NÃO DEVEM SER APRESENTADOS ENTRE ASPAS**

            `"admissao": "2023-01-12",`  **DATAS DEVEM ESTAR NO FORMATO ISO-8601 ENTRE ASPAS DUPLAS**

           ` "nome": "João Paulo", `     **VALORES DE STRING DEVEM SER GERADOS EM UTF-8**

            `"inscricao": "AC85S5",`

            `"ativo": true, `            **CAMPOS LÓGICOS(BOLEANOS) DEVEM SER true OU false**

            `"salario": 1500.50	`       **CAMPOS NUMÉRICOS COM DECIMAL SEPARADOR DEVE SER PONTO**

       ` },`

        `{`

            `"codigo": 403,`

           ` "nome": "Aline Martins",`

            `"inscricao": null,`         **SE FOR NECESSÁRIO EXPRESSAR UM VALOR NULO USE  null**

            `"ativo": true,`

            `"salario": 8754.23`	

        `}`

`]`