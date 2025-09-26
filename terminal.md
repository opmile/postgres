# Comandos `psql`

---

### 1. Acessando e saindo do `psql`

```bash
# Entrar no psql com o usuário padrão (geralmente "postgres")
psql -U postgres

# Entrar em um banco específico
psql -U postgres -d nome_do_banco

# Sair do psql
\q
```

---

### 2. Bancos de dados

```sql
-- Listar bancos existentes
\l

-- Criar um novo banco de dados
CREATE DATABASE nome_do_banco;

-- Conectar-se a um banco de dados
\c nome_do_banco

-- Excluir um banco de dados
DROP DATABASE nome_do_banco;
```

---

### 3. Usuários e permissões

```sql
-- Listar usuários (roles)
\du

-- Criar um novo usuário com senha
CREATE USER nome_usuario WITH PASSWORD 'senha';

-- Dar permissões para criar banco
ALTER USER nome_usuario CREATEDB;

-- Dar permissões de todos os privilégios sobre um banco
GRANT ALL PRIVILEGES ON DATABASE nome_do_banco TO nome_usuario;
```

---

### 4. Tabelas e schemas

```sql
-- Listar todas as tabelas no banco atual
\dt

-- Criar uma tabela simples
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    criado_em TIMESTAMP DEFAULT NOW()
);

-- Visualizar a estrutura de uma tabela
\d usuarios

-- Deletar uma tabela
DROP TABLE usuarios;
```

---

### 5. Consultas rápidas

```sql
-- Inserir dados
INSERT INTO usuarios (nome, email) VALUES ('Alice', 'alice@email.com');

-- Buscar todos os registros
SELECT * FROM usuarios;

-- Filtrar dados
SELECT * FROM usuarios WHERE nome = 'Alice';

-- Atualizar dados
UPDATE usuarios SET nome = 'Alicia' WHERE id = 1;

-- Remover dados
DELETE FROM usuarios WHERE id = 1;
```

---

### 6. Extras úteis

```sql
-- Mostrar o banco conectado
\conninfo

-- Ver todas as colunas de uma tabela
\d+ usuarios

-- Executar um script SQL a partir de um arquivo
\i caminho/do/arquivo.sql
```

---

