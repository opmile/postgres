# `CASCADE`

---

### 1. O que é CASCADE?

No PostgreSQL (e em outros bancos relacionais), quando você **remove ou altera um objeto** (tabela, coluna, constraint, etc.), pode haver outros objetos que **dependem dele**.

* Exemplo: se você tem uma **chave estrangeira** em `pedidos` que aponta para `clientes`, então a tabela `pedidos` **depende** da tabela `clientes`.

O `CASCADE` é uma instrução que diz ao banco:

> "Se eu remover ou alterar este objeto, remova/ajuste automaticamente tudo o que depende dele também."

---

### 2. Onde aparece CASCADE?

* **Ao apagar tabelas**

```sql
DROP TABLE clientes CASCADE;
```

Isso apaga a tabela `clientes` **e todas as tabelas, constraints ou objetos que dependem dela**.
Exemplo: se `pedidos` tem uma foreign key para `clientes`, a tabela `pedidos` será apagada junto.

---

* **Ao apagar constraints**

```sql
ALTER TABLE pedidos DROP CONSTRAINT fk_cliente CASCADE;
```

Se houver outras constraints dependentes de `fk_cliente`, elas também serão removidas.

---

* **Em chaves estrangeiras (no momento da criação)**
  Aqui o `CASCADE` não é sobre apagar a tabela, mas sobre o que acontece com os **dados** quando a tabela "pai" sofre alterações:

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT,
    CONSTRAINT fk_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES clientes(id)
        ON DELETE CASCADE
);
```

Nesse caso, a regra significa:

* Se eu apagar um cliente em `clientes`, todos os pedidos relacionados a esse cliente em `pedidos` serão **apagados automaticamente**.

---

### 3. Por que usar CASCADE?

* **Evita inconsistências**: você não fica com pedidos apontando para um cliente que não existe mais.
* **Simplifica o trabalho**: não precisa apagar manualmente os registros dependentes antes.

---

### 4. Quando usar CASCADE (com cuidado!)

* Use `CASCADE` em **`ON DELETE` ou `ON UPDATE` em foreign keys** quando você quer que as alterações em uma tabela “pai” se propaguem automaticamente para as tabelas “filhas”.
* Use `DROP ... CASCADE` apenas quando tiver certeza de que **pode apagar tudo que depende daquele objeto**. Caso contrário, você pode perder tabelas/constraints importantes sem querer.

---

### 5. Exemplos práticos

#### Sem CASCADE:

```sql
DELETE FROM clientes WHERE id = 1;
```

Erro:

```
ERROR: update or delete on table "clientes" violates foreign key constraint
```

O banco te protege para não deixar pedidos órfãos.

---

#### Com CASCADE na constraint:

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT REFERENCES clientes(id) ON DELETE CASCADE
);
```

Agora:

```sql
DELETE FROM clientes WHERE id = 1;
```

Todos os pedidos do cliente 1 também serão removidos.

---

* `CASCADE` = “propagar” a remoção/alteração para tudo que depende do objeto.
* **Bom uso**: em `ON DELETE CASCADE` para evitar registros órfãos.
* **Uso arriscado**: `DROP TABLE ... CASCADE` sem checar o que mais será apagado.

---

Quando você cria uma **foreign key** (chave estrangeira), você pode definir o que acontece **quando o registro da tabela “pai” é apagado ou alterado**. É aí que entram os parâmetros **`ON DELETE`** e **`ON UPDATE`**.

---

### `ON DELETE CASCADE`

Significa:

* Se você apagar um registro na tabela pai, o banco **apaga automaticamente** todos os registros na tabela filha que apontam para ele.

Exemplo:

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100)
);

CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT REFERENCES clientes(id) ON DELETE CASCADE,
    valor NUMERIC
);
```

Agora, se você fizer:

```sql
DELETE FROM clientes WHERE id = 1;
```

Todos os pedidos que têm `cliente_id = 1` serão removidos automaticamente.

---

### `ON UPDATE CASCADE`

Significa:

* Se você alterar o valor da chave primária de um registro na tabela pai, o banco **atualiza automaticamente** todos os registros da tabela filha que apontam para ele.

Exemplo:

```sql
UPDATE clientes SET id = 10 WHERE id = 1;
```

Todos os pedidos com `cliente_id = 1` terão `cliente_id` atualizado para `10`.

---

### Outras opções além de CASCADE

* `ON DELETE SET NULL`: em vez de apagar os filhos, coloca `NULL` na foreign key.
* `ON DELETE RESTRICT`: impede apagar o pai se existirem filhos.
* `ON UPDATE RESTRICT / SET NULL / CASCADE`: mesmo raciocínio, mas para alterações da chave primária.

---

* **`ON DELETE`** → define o comportamento quando um registro pai é apagado.
* **`ON UPDATE`** → define o comportamento quando a chave primária do pai é alterada.
* **`CASCADE`** → propaga a ação automaticamente para os registros dependentes, evitando inconsistências.

---




