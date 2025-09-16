Perfeito! Vou te passar os **comandos mais usados no PostgreSQL**, explicando a função de cada um e mostrando **um exemplo prático**, como se fosse para um pequeno sistema de back-end em Java. Vamos organizar por categorias: criação, manipulação, consulta e administração.

---

## **1. Criação de banco e tabelas (DDL – Data Definition Language)**

### Criar banco de dados

```sql
CREATE DATABASE loja_virtual;
```

**Exemplo de uso:**
Você vai criar um banco para armazenar produtos, clientes e pedidos de uma aplicação de e-commerce.

---

### Criar tabela

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Exemplo de uso:**
Tabela de clientes para armazenar dados básicos de usuários do seu sistema.

---

### Alterar tabela

```sql
ALTER TABLE clientes ADD COLUMN telefone VARCHAR(20);
```

**Exemplo de uso:**
Adicionar uma nova coluna `telefone` quando o sistema precisar armazenar esse dado.

---

### Excluir tabela

```sql
DROP TABLE clientes;
```

**Exemplo de uso:**
Remover tabelas de teste ou que não são mais necessárias durante o desenvolvimento.

---

## **2. Manipulação de dados (DML – Data Manipulation Language)**

### Inserir registros

```sql
INSERT INTO clientes (nome, email) 
VALUES ('Milena', 'milena@email.com'),
       ('João', 'joao@email.com');
```

**Exemplo de uso:**
Adicionar novos clientes no banco a partir de um formulário da sua aplicação.

---

### Atualizar registros

```sql
UPDATE clientes
SET email = 'milena.nova@email.com'
WHERE nome = 'Milena';
```

**Exemplo de uso:**
Alterar informações de um cliente quando ele atualizar o cadastro.

---

### Excluir registros

```sql
DELETE FROM clientes
WHERE nome = 'João';
```

**Exemplo de uso:**
Remover clientes que solicitaram exclusão do sistema.

---

## **3. Consulta de dados (DQL – Data Query Language)**

### Selecionar tudo

```sql
SELECT * FROM clientes;
```

**Exemplo de uso:**
Listar todos os clientes cadastrados no sistema.

---

### Selecionar colunas específicas

```sql
SELECT nome, email FROM clientes;
```

**Exemplo de uso:**
Gerar relatório com nomes e emails de clientes para enviar newsletters.

---

### Filtros com WHERE

```sql
SELECT * FROM clientes WHERE nome = 'Milena';
```

**Exemplo de uso:**
Buscar o cliente correto para exibir detalhes no painel do administrador.

---

### Ordenação

```sql
SELECT * FROM clientes ORDER BY data_criacao DESC;
```

**Exemplo de uso:**
Mostrar clientes mais recentes primeiro em uma tela de cadastro.

---

### Limite de resultados

```sql
SELECT * FROM clientes LIMIT 10;
```

**Exemplo de uso:**
Paginar resultados na interface, mostrando apenas 10 clientes por página.

---

### Consultas com JOIN

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT REFERENCES clientes(id),
    valor_total NUMERIC(10,2)
);

SELECT c.nome, p.valor_total
FROM clientes c
JOIN pedidos p ON c.id = p.cliente_id;
```

**Exemplo de uso:**
Mostrar quais clientes fizeram pedidos e o valor de cada um.

---

## **4. Controle de transações (TCL – Transaction Control Language)**

### Começar transação

```sql
BEGIN;
```

### Confirmar transação

```sql
COMMIT;
```

### Desfazer transação

```sql
ROLLBACK;
```

**Exemplo de uso:**
Garantir que um conjunto de operações no banco (como criar um pedido e atualizar estoque) só seja aplicado se todas forem bem-sucedidas.

---

## **5. Administração básica (DCL – Data Control Language)**

### Criar usuário

```sql
CREATE ROLE dev WITH LOGIN PASSWORD 'senha123';
```

**Exemplo de uso:**
Criar um usuário para sua aplicação acessar o banco de dados.

---

### Dar privilégios

```sql
GRANT ALL PRIVILEGES ON DATABASE loja_virtual TO dev;
```

**Exemplo de uso:**
Permitir que o usuário `dev` consiga criar tabelas e inserir dados na aplicação.

---

### Revogar privilégios

```sql
REVOKE ALL PRIVILEGES ON DATABASE loja_virtual FROM dev;
```

**Exemplo de uso:**
Restringir acesso de um usuário que não deveria mais manipular o banco.

---

