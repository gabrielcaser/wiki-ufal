---
title: pool_conexao<Em construção>
---
Como ferramenta de pool de conexão foi adotado o Pgbouncer por ser uma ferramenta que tem a especifica função, é leve e é bem difundido na comunidade Postgresql.

O objetivo de ter um pool de conexão é primeiro evitar que as aplicações tenham que abrir sempre uma nova conexão, pois existe um custo computacional para essa operação, quando escalada pode comprometer a performance da aplicação.

Para demonstrar o ganho do uso do pool de conexão, foi criado uma aplicação para se conectar com e sem um pool de conexão, o utilizado foi o pool do psycopg.

![image](uploads/814e30e3d695c9a49aed672a8e24267e/image.png)

A consulta utilizada, foi uma do processo de pagamento.