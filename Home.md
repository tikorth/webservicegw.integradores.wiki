## Documentation for Guardian Web Integrators (South America)

PDF documentation of the Guardian Web WebService, data for requesting the authentication token and access to the fueling API

[PDF Documentação PT/BR](https://drive.google.com/file/d/1Xsucu_XSX8c4x0NR3keAeYk2AVFmpEfF/view?usp=drive_link)

[PDF Documentation EN](https://drive.google.com/file/d/1nUZ_NV3kzQwyjS1hPzSh6VtzrWTje-FS/view?usp=drive_link)

Example of a JSON object representing a set of fuelings/transfers (note fields may vary according to the customer's profile)

[JSON example](https://github.com/tikorth/webservicegw.integradores/blob/main/abastecimentos.json)

[Postman sample collection](https://drive.google.com/file/d/1SRqzRzy6Qvi0v-JTvzJC22kFQ604A0jw/view?usp=drive_link)

Guias para todos os recursos da solução Guardian Web

[Guardian Web plataforma de guias](https://guardianweb.com.br/guias/)

**Note to the integrator**

Authentication is only used for token generation, with a lifespan of 10 minutes and a limit of 24 tokens per day, this token limit varies according to the customer's subscription type.

Starting from 01/2024, our API will adopt a new policy for the publication of fueling data. After an initial query by a client application, this fueling data will no longer be available (by default) in subsequent queries. This change was implemented to accommodate requests from customers who prefer not to manage the tracking of data already processed on the client side.

**Assumptions**

This document was prepared assuming that the reader already has knowledge and practical experience in specific areas, including accessing REST APIs, handling JWT tokens, manipulating data in JSON format, and developing integrations with client-side databases.