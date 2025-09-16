# ACID

O conceito **ACID** é um conjunto de propriedades fundamentais que garantem a confiabilidade das transações em um banco de dados relacional. Cada letra representa uma característica essencial:

### 1. **Atomicidade (Atomicity)**

* Uma transação é **atômica**, ou seja, ela acontece por completo ou não acontece.
* Se qualquer parte da transação falhar, o banco de dados reverte tudo ao estado anterior.
* Exemplo: em um sistema bancário, se você transfere R\$100 de uma conta para outra, a operação de **debitar** e a de **creditar** precisam ocorrer juntas. Se uma delas falhar, nenhuma é aplicada.

### 2. **Consistência (Consistency)**

* O banco de dados deve sempre permanecer em um estado **válido** antes e depois da transação.
* As regras de integridade, restrições e relacionamentos precisam ser respeitadas.
* Exemplo: você não pode cadastrar um pedido com um cliente inexistente, porque existe uma chave estrangeira que mantém a consistência.

### 3. **Isolamento (Isolation)**

* Transações simultâneas não devem interferir nos resultados umas das outras.
* Cada transação “enxerga” o banco como se estivesse sozinha, mesmo que várias ocorram ao mesmo tempo.
* Exemplo: se dois usuários tentam comprar o último ingresso ao mesmo tempo, apenas uma transação deve ser confirmada, evitando que ambos achem que conseguiram o mesmo ingresso.

### 4. **Durabilidade (Durability)**

* Depois que uma transação é confirmada (**COMMIT**), seus efeitos permanecem no banco de dados, mesmo que haja falha no sistema.
* Isso geralmente é garantido por mecanismos de logs, gravações em disco e backups.
* Exemplo: se você finaliza um pedido em um e-commerce, esse pedido não desaparece mesmo que o servidor caia segundos depois.

---

Resumindo: **ACID garante que transações sejam confiáveis, mesmo em cenários de falha ou concorrência.**
Esse é um dos grandes diferenciais dos bancos relacionais, e o motivo pelo qual são amplamente usados em contextos críticos, como finanças, saúde e gestão empresarial.


