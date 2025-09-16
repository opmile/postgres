# `JOIN`

O `JOIN` no SQL serve para **combinar dados de duas ou mais tabelas em uma mesma consulta**, relacionando-as por uma condição lógica — geralmente usando a **chave primária** de uma tabela e a **chave estrangeira** da outra.

---

### Sintaxe genérica

```sql
SELECT colunas
FROM tabela1
JOIN tabela2 ON tabela1.coluna = tabela2.coluna;
```

* `tabela1` e `tabela2`: tabelas que você quer unir.
* `ON tabela1.coluna = tabela2.coluna`: condição que define como as linhas se relacionam.

---

### Como funciona

1. O banco pega todas as linhas da `tabela1` e da `tabela2`.
2. Ele compara as colunas indicadas no `ON`.
3. Para cada par que satisfaz a condição, ele junta os dados em uma única linha de resultado.

---

### Exemplo direto

Se `clientes.id` está relacionado com `pedidos.cliente_id`, você pode unir assim:

```sql
SELECT clientes.nome, pedidos.valor_total
FROM clientes
JOIN pedidos ON clientes.id = pedidos.cliente_id;
```

Pensa assim: cada tabela é um **conjunto independente de dados**.

* `clientes` guarda informações sobre pessoas (id, nome, email etc.).
* `pedidos` guarda informações sobre compras (id, data, valor, cliente\_id).

Sozinhas, essas tabelas não se “enxergam”. Mas quando você faz um `JOIN`, o banco cruza as duas usando uma coluna em comum (ex.: `clientes.id = pedidos.cliente_id`).

No exemplo:

1. O banco olha para `clientes.id` e `pedidos.cliente_id`.
2. Sempre que encontra um par igual (ex.: cliente com id = 1 e pedido com cliente\_id = 1), ele **junta os dados numa única linha temporária**.
3. Agora essa linha contém colunas das duas tabelas ao mesmo tempo.

Por isso você pode pedir no `SELECT`:

* `clientes.nome` (vem da tabela `clientes`),
* `pedidos.valor_total` (vem da tabela `pedidos`).

---

## Usando Alias

No SQL, quando você dá um **alias** para uma tabela, fica mais prático escrever e ler a consulta, principalmente quando você está usando `JOIN` e tem que repetir muito os nomes.

---

### Sintaxe sem alias

```sql
SELECT clientes.nome, pedidos.valor_total
FROM clientes
JOIN pedidos ON clientes.id = pedidos.cliente_id;
```

Funciona normalmente.

---

### Sintaxe com alias

```sql
SELECT c.nome, p.valor_total
FROM clientes c
JOIN pedidos p ON c.id = p.cliente_id;
```

Aqui:

* `clientes c` significa: “vou chamar a tabela `clientes` de `c` dentro desta query”.
* `pedidos p` significa: “vou chamar a tabela `pedidos` de `p` dentro desta query”.

Depois disso, em vez de escrever `clientes.nome`, basta escrever `c.nome`.

---

### Por que usar alias?

1. **Economia de digitação**: em joins grandes, evita ficar repetindo o nome da tabela inteiro.
2. **Clareza**: quando há muitas tabelas, fica mais fácil acompanhar com `c`, `p`, `i` etc.
3. **Obrigatório em alguns casos**: quando duas tabelas têm colunas com o mesmo nome (ex.: `id`), você precisa usar o alias para dizer de qual tabela está pegando.

---

Ótimo — vamos passo a passo e de forma prática. Vou assumir duas tabelas simples que já usamos antes: `clientes` e `pedidos`. Primeiro mostro a estrutura mínima usada nos exemplos, depois explico cada tipo de `JOIN` com sintaxe e exemplos práticos (incluindo casos reais que costumam confundir).

# Estrutura de exemplo

```sql
CREATE TABLE clientes (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE
);

CREATE TABLE pedidos (
  id SERIAL PRIMARY KEY,
  cliente_id INT NOT NULL,          -- foreign key para clientes.id
  data_pedido TIMESTAMP DEFAULT NOW(),
  valor_total NUMERIC(10,2),
  CONSTRAINT fk_pedidos_cliente FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);
```

Exemplo de alguns dados:

```sql
INSERT INTO clientes (nome, email) VALUES
('Milena', 'milena@example.com'),
('João',   'joao@example.com'),
('Maria',  'maria@example.com');

INSERT INTO pedidos (cliente_id, data_pedido, valor_total) VALUES
(1, '2025-09-01', 100.00),
(1, '2025-09-05',  50.00),
(2, '2025-08-20', 200.00);
```

---

## Tipos de `JOIN`

### 1) INNER JOIN — só linhas que têm correspondência em ambas as tabelas

Retorna apenas clientes que têm pedidos.

Sintaxe:

```sql
SELECT <colunas>
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id;
```

Exemplo prático:

```sql
SELECT c.id AS cliente_id, c.nome, p.id AS pedido_id, p.valor_total
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id
ORDER BY c.id, p.data_pedido;
```

Resultado (exemplo):

```
cliente_id | nome   | pedido_id | valor_total
-----------+--------+-----------+------------
1          | Milena | 1         | 100.00
1          | Milena | 2         |  50.00
2          | João   | 3         | 200.00
```

---

### 2) LEFT JOIN — todos da tabela à esquerda, com dados da direita quando existirem

Útil quando você quer listar todos os clientes e, quando houver, seus pedidos. Clientes sem pedidos aparecem com colunas do pedido em `NULL`.

Sintaxe:

```sql
SELECT c.id, c.nome, p.id AS pedido_id, p.valor_total
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id;
```

Exemplo com cliente sem pedido:

```
cliente_id | nome   | pedido_id | valor_total
-----------+--------+-----------+------------
1          | Milena | 1         | 100.00
1          | Milena | 2         |  50.00
2          | João   | 3         | 200.00
3          | Maria  | NULL      | NULL
```

**Observação importante sobre filtros:**
Se você filtrar com `WHERE p.data_pedido > '2025-09-01'` *depois* do `LEFT JOIN`, as linhas em que `p.*` é `NULL` serão removidas (isso transforma o resultado em um `INNER JOIN` lógico). Se quiser filtrar pedidos mantendo clientes sem pedidos, coloque a condição no `ON`:

```sql
-- mantém clientes sem pedidos, e só junta pedidos recentes
FROM clientes c
LEFT JOIN pedidos p
  ON p.cliente_id = c.id AND p.data_pedido > '2025-09-01'
```

---

### 3) RIGHT JOIN e FULL OUTER JOIN

* `RIGHT JOIN`: análogo ao `LEFT JOIN`, mas preserva todas as linhas da tabela da direita. É pouco usado; prefira inverter a ordem e usar `LEFT JOIN`.
* `FULL OUTER JOIN`: preserva linhas de **ambas** as tabelas — útil para comparar tabelas e ver itens que não têm correspondência no outro lado.

Sintaxe FULL:

```sql
SELECT c.id AS cliente_id, c.nome, p.id AS pedido_id
FROM clientes c
FULL OUTER JOIN pedidos p ON p.cliente_id = c.id;
```

---

# 4) JOIN com agregação (ex.: total de pedidos por cliente)

Quer contar quantos pedidos cada cliente tem e o total gasto? Use `GROUP BY` e `COALESCE` para tratar `NULL`.

```sql
SELECT
  c.id,
  c.nome,
  COUNT(p.id) AS total_pedidos,
  COALESCE(SUM(p.valor_total), 0) AS total_gasto
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
GROUP BY c.id, c.nome
ORDER BY total_pedidos DESC;
```

`COALESCE` transforma `NULL` em 0 para clientes sem pedidos.

---

### 5) Pegar o pedido mais recente por cliente (duas formas úteis no PostgreSQL)

**a) `DISTINCT ON` (Postgres-specific — curto e eficiente)**

```sql
SELECT DISTINCT ON (c.id)
  c.id, c.nome, p.id AS pedido_id, p.data_pedido, p.valor_total
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
ORDER BY c.id, p.data_pedido DESC;
```

`DISTINCT ON (c.id)` mantém apenas a primeira linha por `c.id` segundo a ordenação — assim pega o pedido mais recente.

**b) `ROW_NUMBER()` com janela (padrão SQL, mais versátil)**

```sql
SELECT id, nome, pedido_id, data_pedido, valor_total
FROM (
  SELECT c.id, c.nome, p.id AS pedido_id, p.data_pedido, p.valor_total,
         ROW_NUMBER() OVER (PARTITION BY c.id ORDER BY p.data_pedido DESC) AS rn
  FROM clientes c
  LEFT JOIN pedidos p ON p.cliente_id = c.id
) t
WHERE rn = 1;
```

Essa forma é útil se você quiser top-N por cliente (rn <= N).

---

### 6) Boas práticas de sintaxe e clareza

* Prefira aliases curtos: `clientes c`, `pedidos p`.
* Especifique as colunas ao invés de `SELECT *` — melhora performance e evita ambiguidade.
* Sempre qualifique colunas ambíguas: `c.id`, `p.id`.
* Use `CONSTRAINT` ao criar foreign keys (você já tem `fk_pedidos_cliente`) — facilita gerenciar/identificar as regras.

---

### 7) Performance e indices

* `PRIMARY KEY` automaticamente cria índice em `clientes.id`.
* **Crie índice na coluna de foreign key** (`pedidos.cliente_id`) para acelerar joins:

```sql
CREATE INDEX idx_pedidos_cliente_id ON pedidos (cliente_id);
```

* Use `EXPLAIN ANALYZE <sua_query>` para ver o plano de execução e onde otimizar.

---

### 8) Outros pontos úteis rápidos

* **`USING(col)`**: atalho quando as colunas têm o mesmo nome em ambas as tabelas; ele elimina duplicação do resultado. Ex.: `JOIN pedidos USING (cliente_id)` — só funciona se *ambas* as tabelas tiverem a coluna `cliente_id`.
* **Evite `NATURAL JOIN`**: junta automaticamente por colunas com mesmo nome; pode causar bugs silenciosos se o schema mudar.
* **Filtro no `ON` vs `WHERE`**: lembre que filtros no `WHERE` aplicados a colunas da tabela direita de um `LEFT JOIN` removem as linhas com `NULL`. Coloque filtros no `ON` se quiser preservar as linhas da esquerda.

---


