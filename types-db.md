# Banco de Dados Relacional e Não Relacional

---

Um **banco de dados relacional (RDBMS – Relational Database Management System)** é um sistema que organiza os dados em **tabelas** (também chamadas de relações). Essas tabelas têm uma estrutura bem definida, composta por:

* **Colunas (ou atributos):** definem os tipos de dados que podem ser armazenados (ex.: nome, idade, e-mail).
* **Linhas (ou tuplas):** representam registros individuais (cada pessoa, pedido ou produto).
* **Chave primária (Primary Key):** um campo ou conjunto de campos que identifica de forma única cada linha da tabela. Por exemplo, `id_cliente`.
* **Chave estrangeira (Foreign Key):** um campo que estabelece uma relação entre tabelas diferentes, apontando para a chave primária de outra tabela. Exemplo: `id_cliente` em uma tabela de `pedidos` se refere ao `id_cliente` da tabela `clientes`.

Esse modelo foi proposto por Edgar F. Codd na década de 1970 e é amplamente utilizado porque garante **consistência, integridade e facilidade de consulta** por meio da linguagem SQL.

### Diferenças para bancos de dados não relacionais (NoSQL)

* **Relacionais:**

  * Estrutura rígida (schema fixo: tabelas, colunas bem definidas).
  * Uso de SQL para consultas.
  * Forte consistência dos dados.
  * Excelente para cenários em que relações entre dados são importantes e precisam ser garantidas.

* **Não relacionais (NoSQL):**

  * Estrutura mais flexível (documentos, chave-valor, colunas largas ou grafos).
  * Podem dispensar schemas rígidos.
  * Mais voltados para escalabilidade horizontal e grandes volumes de dados.
  * Usados em cenários que exigem performance com dados não estruturados ou que mudam com frequência.

### Quando usar **bancos relacionais** (ex.: PostgreSQL, MySQL)

1. **E-commerce**

   * Tabelas: `clientes`, `produtos`, `pedidos`, `pagamentos`.
   * Um pedido precisa sempre estar vinculado a um cliente e a um conjunto de produtos.
   * O relacionamento entre as tabelas garante integridade: não pode haver um pedido sem cliente, nem pagamento sem pedido.
   * O Java aqui se integra bem via JDBC, JPA/Hibernate, com queries que utilizam `JOIN` e transações que garantem atomicidade (ACID).

2. **Sistema bancário/financeiro**

   * Operações de débito e crédito precisam ser consistentes.
   * Uma transferência só é confirmada se os dois lados (saída e entrada) forem registrados corretamente.
   * Relacional é a melhor escolha por causa das **transações ACID** (Atomicidade, Consistência, Isolamento, Durabilidade).

3. **Sistema de gestão (ERP, CRM)**

   * Relacionamentos complexos entre clientes, fornecedores, notas fiscais, contratos.
   * Os dados mudam menos em termos de estrutura, mas exigem consistência e regras de integridade fortes.

---

### Quando usar **bancos não relacionais** (ex.: MongoDB, Redis, Neo4j)

1. **Redes sociais**

   * Posts, comentários, curtidas, compartilhamentos têm formatos que variam e podem crescer muito em volume.
   * Estruturas como documentos (MongoDB) ou grafos (Neo4j) são mais adequadas que tabelas rígidas.
   * O back-end em Java pode modelar posts como documentos JSON no MongoDB, sem precisar alterar schema toda hora.

2. **Sistemas de cache de alto desempenho**

   * Exemplo: armazenar sessões de usuários autenticados ou resultados de consultas frequentes.
   * Redis é muito usado para chave-valor e integração com frameworks Java (Spring, por exemplo).
   * Garante performance absurda para dados temporários sem precisar da sobrecarga de um relacional.

3. **Aplicações de analytics em tempo real**

   * Coleta de logs, eventos de navegação ou métricas de IoT.
   * O formato de dados pode ser variável e o volume gigantesco.
   * Cassandra ou MongoDB permitem escalabilidade horizontal para lidar com esses fluxos de dados.

---

### Regra prática 

* Se o sistema tem **entidades bem definidas e relacionamentos fortes**, prefira um **relacional** (PostgreSQL é ótima escolha).
* Se o sistema lida com **dados dinâmicos, semi-estruturados ou precisa escalar absurdamente**, considere um **NoSQL**.
* Em muitos casos, projetos Java usam os dois: um relacional como base e um NoSQL como apoio (por exemplo, PostgreSQL + Redis).

---

## PostgreSQL x SQL

---

### SQL

SQL (**Structured Query Language**) é a linguagem padrão para **criação, manipulação e consulta de dados em bancos relacionais**.
Ela é definida por normas da ISO/ANSI e serve para interagir com qualquer RDBMS (Relational Database Management System).

Com SQL, você pode:

* **Definir dados (DDL – Data Definition Language):** criar e alterar tabelas, índices, visões (`CREATE`, `ALTER`, `DROP`).
* **Manipular dados (DML – Data Manipulation Language):** inserir, atualizar e remover registros (`INSERT`, `UPDATE`, `DELETE`).
* **Consultar dados (DQL – Data Query Language):** selecionar e filtrar registros (`SELECT`, `WHERE`, `JOIN`).
* **Controlar transações (TCL – Transaction Control Language):** `COMMIT`, `ROLLBACK`.
* **Gerenciar permissões (DCL – Data Control Language):** `GRANT`, `REVOKE`.

---

### SQL padrão vs. PostgreSQL

O SQL é padronizado, mas cada banco de dados implementa o padrão com **extensões próprias**, limitações e sintaxe particular. O PostgreSQL segue bastante próximo do padrão ANSI SQL, mas também tem recursos adicionais.

#### Diferenças principais:

1. **Tipos de dados**

   * **SQL padrão:** tipos básicos como `INTEGER`, `CHAR`, `VARCHAR`, `DATE`.
   * **PostgreSQL:** além dos básicos, oferece tipos avançados como `JSON/JSONB`, `ARRAY`, `UUID`, `HSTORE` (chave-valor), `INET` (endereços IP).

2. **Funções e operadores**

   * **SQL padrão:** funções matemáticas e de string mais restritas.
   * **PostgreSQL:** centenas de funções adicionais (`string_agg`, `unnest`, funções de janela avançadas) e operadores customizáveis.

3. **Extensibilidade**

   * **SQL padrão:** segue o modelo fixo de comandos definidos.
   * **PostgreSQL:** permite criar tipos de dados, operadores, funções e até linguagens procedurais personalizadas (como PL/pgSQL, PL/Python).

4. **Conformidade com o padrão**

   * O PostgreSQL tem alta compatibilidade com ANSI SQL, mas **alguns comandos** podem variar em detalhes (por exemplo, o tratamento de `LIMIT` e `OFFSET` não existe no SQL ANSI, mas é nativo no PostgreSQL).

5. **Recursos exclusivos**

   * Controle avançado de concorrência (MVCC – Multi-Version Concurrency Control).
   * Suporte a CTEs recursivas (`WITH RECURSIVE`).
   * Suporte a JSON com indexação eficiente (`GIN indexes`).
   * Triggers e regras muito poderosas.

---

### Exemplo prático

**SQL ANSI (padrão):**

```sql
SELECT nome, idade
FROM clientes
WHERE idade > 18
ORDER BY idade;
```

**PostgreSQL (extensão):**

```sql
SELECT nome, idade,
       json_build_object('cidade', cidade, 'uf', estado) AS endereco_json
FROM clientes
WHERE idade > 18
ORDER BY idade
LIMIT 10 OFFSET 20;
```

* O `json_build_object` é uma função nativa do PostgreSQL (não existe no padrão).
* `LIMIT/OFFSET` também é específico do PostgreSQL (o padrão ANSI usa `FETCH FIRST N ROWS ONLY`).

---

Em resumo: **SQL é a linguagem comum que todos os bancos relacionais entendem**, mas cada sistema adiciona seus próprios "dialetos". O PostgreSQL é considerado um dos mais ricos e próximos do padrão, mas com extensões poderosas que facilitam aplicações modernas.






