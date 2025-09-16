# Relacionamento entre Tabelas

---

## 1. Conceito

* **Chave Primária (PRIMARY KEY):** identifica de forma **única** um registro na tabela.

  * Ex.: cada cliente tem um `id` exclusivo.

* **Chave Estrangeira (FOREIGN KEY):** cria um **vínculo** entre tabelas, apontando para a chave primária de outra tabela.

  * Ex.: cada pedido precisa estar vinculado a um cliente.

Assim, os relacionamentos **evitam dados inconsistentes**: você não consegue cadastrar um pedido sem que exista um cliente válido.

---

### O que é uma regra (constraint)?

No PostgreSQL (e em qualquer banco relacional), quando você define **PRIMARY KEY** ou **FOREIGN KEY**, você está criando uma **constraint** (restrição).
Essa constraint é literalmente uma **regra que o banco vai aplicar automaticamente** para manter a consistência dos dados.

---

### Exemplo com chave primária simples

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome TEXT NOT NULL
);
```

Aqui o PostgreSQL cria a regra:

* **“cada valor em `id` deve ser único e não pode ser nulo”**.
  Se você tentar cadastrar dois clientes com `id = 1`, o banco **bloqueia**.

---

### 3. Exemplo com chave estrangeira

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT REFERENCES clientes(id)
);
```

Aqui temos outra regra:

* **“cada valor em `cliente_id` precisa existir em `clientes.id`”**.
  Se você tentar inserir um `pedido` com `cliente_id = 999` sem que exista esse cliente, o banco **bloqueia**.

---

### Exemplo com chave primária composta 

```sql
CREATE TABLE itens_pedido (
    pedido_id INT,
    produto_id INT,
    quantidade INT NOT NULL,

    PRIMARY KEY (pedido_id, produto_id)
);
```

Aqui a regra é:

* **“não pode existir mais de uma linha com a mesma combinação `pedido_id + produto_id`”**.

Isso evita duplicação do mesmo produto no mesmo pedido.

Exemplo prático:

```sql
-- válido
INSERT INTO itens_pedido VALUES (1, 10, 2);  

-- válido (outro produto no mesmo pedido)
INSERT INTO itens_pedido VALUES (1, 11, 1);  

-- inválido (mesmo produto repetido no mesmo pedido)
INSERT INTO itens_pedido VALUES (1, 10, 5);
-- ERRO: duplicate key value violates unique constraint
```

---

* **Constraint** = regra que o banco aplica.
* **Primary Key** = regra de unicidade + não nulo.
* **Foreign Key** = regra de integridade referencial (valor precisa existir na outra tabela).
* **Primary Key composta** = regra de unicidade sobre **a combinação de colunas**.

---

## 2. Sintaxe básica

### Criar chave primária

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

### Criar chave estrangeira

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    data TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    cliente_id INT REFERENCES clientes(id) -- chave estrangeira
);
```

Quando você cria uma **chave estrangeira**, o PostgreSQL cria uma **regra de integridade referencial**. Essa regra (o constraint) serve para garantir que:

* Se você colocar um valor em `cliente_id` na tabela `pedidos`, esse valor **precisa existir** no campo `id` da tabela `clientes`.
* Se alguém tentar inserir um `cliente_id` que não existe, o banco dá erro.

Essa regra é chamada de **constraint** (restrição).

---

### Exemplo sem nome explícito

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT REFERENCES clientes(id)
);
```

Aqui o PostgreSQL cria a regra automaticamente, mas também gera um **nome automático** para ela, tipo:

```
pedidos_cliente_id_fkey
```

Esse nome é técnico, você não escolheu.

---

### Exemplo com nome explícito

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT,
    CONSTRAINT fk_cliente FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);
```

Aqui você disse:

* “Essa regra vai se chamar `fk_cliente`”.

Ou seja, **o apelido é o nome que você dá para a regra (constraint)**.

---

### Por que isso importa?

Imagine que você precise **remover ou alterar** essa chave estrangeira depois.

* Se o nome foi automático, você vai ter que descobrir qual é (`pedidos_cliente_id_fkey`).
* Se você mesmo deu o nome (`fk_cliente`), é só referenciar direto:

```sql
ALTER TABLE pedidos DROP CONSTRAINT fk_cliente;
```

---

* **A regra (constraint)** = é a verificação que o banco aplica para garantir integridade (não deixar `cliente_id` apontar para um cliente inexistente).
* **O apelido (nome da constraint)** = é só o nome que você escolhe para essa regra, para ficar legível e fácil de manipular depois.

---

## 3. Exemplos práticos de relacionamentos

### a) **Relacionamento 1:N (um-para-muitos)**

Um cliente pode ter vários pedidos.

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    data TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valor_total NUMERIC(10,2),
    cliente_id INT NOT NULL,
    CONSTRAINT fk_cliente FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);
```

* Aqui, `pedidos.cliente_id` aponta para `clientes.id`.
* `CONSTRAINT fk_cliente` dá um nome para a restrição (boa prática, ajuda no debug).

---

### b) **Relacionamento N:N (muitos-para-muitos)**

Um pedido pode ter vários produtos, e um produto pode estar em vários pedidos.
Nesse caso criamos uma **tabela intermediária** (tabela de associação):

```sql
CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco NUMERIC(10,2) NOT NULL
);

CREATE TABLE pedidos_produtos (
    pedido_id INT,
    produto_id INT,
    quantidade INT DEFAULT 1,
    PRIMARY KEY (pedido_id, produto_id),
    FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
    FOREIGN KEY (produto_id) REFERENCES produtos(id)
);
```

* Aqui, a tabela `pedidos_produtos` faz o elo entre `pedidos` e `produtos`.
* A chave primária composta `(pedido_id, produto_id)` garante que um mesmo produto não seja duplicado no mesmo pedido.

---

### c) **Relacionamento 1:1 (um-para-um)**

Exemplo: cada cliente tem **um único endereço**.

```sql
CREATE TABLE enderecos (
    id SERIAL PRIMARY KEY,
    cliente_id INT UNIQUE,
    rua VARCHAR(100),
    cidade VARCHAR(50),
    FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);
```

* O `UNIQUE` em `cliente_id` garante que cada cliente só tenha **um** endereço.

---

### 4. Regras importantes

1. A tabela que contém a chave estrangeira é chamada de **tabela filha**.
2. A tabela apontada pela chave primária é chamada de **tabela pai**.
3. O PostgreSQL **impede inserções inválidas**: não dá pra criar um pedido para um cliente que não existe.
4. É possível definir ações automáticas com `ON DELETE` e `ON UPDATE`, como:

   * `ON DELETE CASCADE`: se o cliente for excluído, seus pedidos também são.
   * `ON DELETE SET NULL`: se o cliente for excluído, o campo `cliente_id` fica nulo no pedido.

Exemplo:

```sql
CONSTRAINT fk_cliente FOREIGN KEY (cliente_id)
REFERENCES clientes(id)
ON DELETE CASCADE
```

---

