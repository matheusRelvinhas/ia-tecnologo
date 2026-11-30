# Resumo – Modelagem de Banco de Dados
## Unidade 4: Implementação e Manipulação de Dados (SQL)

---

## 1. Linguagens de Consulta x Linguagens de Programação

| Aspecto | Linguagens de programação (Java, Python, C#, JavaScript) | SQL |
|---|---|---|
| **Paradigma** | **Imperativo**: define *como* resolver o problema, passo a passo | **Declarativo**: define *o que* se quer obter |
| **Exemplo (média de idades)** | Variável de soma, laço de repetição, divisão e exibição | `SELECT AVG(idade) AS media_idades FROM pessoas;` |
| **Quem executa o processo** | O programador | O SGBD, que otimiza e executa |

> **Analogia da pizza:** na abordagem declarativa você pede "pizza grande de pepperoni" e o restaurante cuida do resto; na imperativa, você detalha cada etapa do preparo.

### Vantagens da abordagem declarativa
- **Simplicidade e legibilidade:** próxima da linguagem natural (`SELECT nome FROM clientes WHERE idade > 25`).
- **Otimização automática:** o SGBD escolhe a estratégia de execução mais eficiente (índices, planos de execução, ordenação).
- **Portabilidade:** o padrão SQL (ISO/IEC 9075) permite que a maioria dos comandos funcione em sistemas diferentes.
- **Produtividade:** consultas complexas sem implementar algoritmos de manipulação.

### Integração
SQL e linguagens de programação **se complementam**: a linguagem de programação cuida da lógica de controle, da interface e das regras de negócio; o SQL cuida da persistência e da recuperação dos dados.

---

## 2. Tipos de Dados Fundamentais

A escolha correta do tipo afeta **desempenho, integridade e armazenamento**. Tipos grandes demais desperdiçam espaço; pequenos demais podem causar *overflow* ou perda de dados.

### Textuais
| Tipo | Característica | Uso ideal |
|---|---|---|
| **CHAR(n)** | Tamanho **fixo** (completa com espaços) | Códigos de produto, placas, UF (`CHAR(2)`) |
| **VARCHAR(n)** | Tamanho **variável**, até um limite | Nomes, cidades, descrições curtas |
| **TEXT** | Textos longos (variações: LONGTEXT, CLOB) | Descrições detalhadas, comentários, artigos |

### Numéricos
| Tipo | Característica | Uso ideal |
|---|---|---|
| **INTEGER (INT)** | Inteiros (cerca de -2,1 bi a 2,1 bi) | Identificadores, contadores |
| **BIGINT** | Inteiros de grande magnitude | Grandes volumes de dados |
| **DECIMAL / NUMERIC** | Precisão **exata**, define total de dígitos e casas decimais | **Valores monetários** |
| **FLOAT / DOUBLE** | Ponto flutuante, precisão aproximada | Cálculos científicos e medições |

> **Nunca use FLOAT ou DOUBLE para dinheiro:** a representação binária causa erros de arredondamento. Use `DECIMAL(10,2)`.

### Temporais
| Tipo | Armazena |
|---|---|
| **DATE** | Apenas a data (`YYYY-MM-DD`) |
| **TIME** | Apenas o horário |
| **DATETIME / TIMESTAMP** | Data e hora; o `TIMESTAMP` é muito usado para rastrear alterações |

### Lógicos
- **BOOLEAN:** verdadeiro/falso, usado em *flags* e status (ex.: `ativo`, `email_verificado`). Alguns SGBDs o implementam como `TINYINT(1)` (0 e 1).

### Desafio prático da aula
Criar uma coluna `preco` do tipo **FLOAT**, inserir `9.99`, multiplicar por 100 e comparar com uma coluna `DECIMAL(10,2)` para observar a imprecisão.

---

## 3. Comandos DML (Data Manipulation Language)

Conjunto de comandos para **manipular os dados** armazenados. Ciclo de vida de um produto: `INSERT` (cadastro) → `SELECT` (consulta) → `UPDATE` (reajuste) → `DELETE` (descontinuação).

### INSERT
```sql
INSERT INTO clientes (nome, email, data_nascimento, ativo)
VALUES ('João Silva', 'joao@email.com', '1985-03-15', TRUE);
```
- **Inserção múltipla:** uma única instrução com vários conjuntos de valores, mais eficiente.

### SELECT
Estrutura: `SELECT colunas FROM tabela WHERE condição GROUP BY ... ORDER BY ...`

| Objetivo | Exemplo |
|---|---|
| Filtrar | `SELECT nome, email FROM clientes WHERE ativo = TRUE;` |
| Ordenar | `SELECT nome, preco FROM produtos ORDER BY preco DESC;` |
| Agregar | `SELECT categoria, COUNT(*), AVG(preco) FROM produtos GROUP BY categoria;` |

> **Ordem lógica de execução (padrão SQL):** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`.

### UPDATE
```sql
UPDATE produtos SET preco = preco * 1.10 WHERE categoria = 'Eletrônicos';
```

### DELETE
```sql
DELETE FROM clientes WHERE ativo = FALSE AND data_ultimo_acesso < '2020-01-01';
```

> **Sempre use `WHERE` em `UPDATE` e `DELETE`**, para não alterar ou apagar todos os registros.

### DELETE x TRUNCATE
| Comando | Funcionamento |
|---|---|
| `DELETE FROM tabela` | Remove linhas uma a uma e pode ser desfeito (`ROLLBACK`) |
| `TRUNCATE TABLE tabela` | Apaga tudo de uma vez, muito mais rápido, geralmente sem desfazer. Usar com extremo cuidado |

### Segurança em operações DML
Em produção, use **transações** (`BEGIN TRANSACTION`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`) e **nunca** execute `UPDATE`/`DELETE` sem `WHERE`.

---

## 4. Operadores e Funções Essenciais

| Categoria | Itens |
|---|---|
| **Comparação** | `=`, `<>` ou `!=`, `>`, `<`, `>=`, `<=`, `LIKE` (padrões), `IN` (conjunto), `BETWEEN` (intervalo) |
| **Lógicos** | `AND`, `OR`, `NOT`, `IS NULL`, `IS NOT NULL` |
| **Agregação** | `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()` |
| **String** | `UPPER()`, `LOWER()`, `SUBSTRING()`, `CONCAT()` |

---

## 5. JOINs: Relacionando Tabelas

| Tipo | O que retorna | Analogia |
|---|---|---|
| **INNER JOIN** | Apenas registros com correspondência **nas duas tabelas** | Pessoas que estão nas duas listas |
| **LEFT JOIN** | **Todos** os registros da tabela à esquerda, com `NULL` onde não há par | Todos os clientes, inclusive quem nunca comprou |

```sql
SELECT c.nome, COUNT(v.id) AS total_vendas
FROM clientes c
LEFT JOIN vendas v ON c.id = v.id_cliente
GROUP BY c.id, c.nome;
```
O `GROUP BY` agrupa as linhas por cliente e a função de agregação (`COUNT`) resume cada grupo em um único valor.

> **Dica de um DBA (seção "Em Foco"):** muitas vezes é melhor criar várias consultas simples do que uma muito complexa, o que facilita a manutenção e o trabalho do otimizador.

---

## 6. Ferramentas para Desenvolvimento SQL

| Ferramenta | Perfil | Principais recursos |
|---|---|---|
| **MySQL Workbench** | Ferramenta oficial da Oracle para MySQL | Modelagem visual (gera DDL), editor SQL com autocompletar, administração do servidor (usuários, backup, desempenho) e assistentes de migração |
| **pgAdmin** | Mais popular para PostgreSQL, **baseada na web** | Query Tool com plano de execução (`EXPLAIN`), gerenciamento visual de objetos, dashboards de monitoramento |
| **Alternativas** | DBeaver (multiplataforma), HeidiSQL (Windows), Sequel Pro (macOS), DataGrip (JetBrains) | |

### Boas práticas em scripts
- **Organização e documentação:** comentários, seções (criação de tabelas, dados iniciais) e formatação consistente.
- **Transações** para operações críticas (`START TRANSACTION` ... `COMMIT`/`ROLLBACK`).
- **Análise de planos de execução:** `EXPLAIN` (MySQL) e `EXPLAIN ANALYZE` (PostgreSQL).
- **Monitoramento:** log de consultas lentas (MySQL) e `ANALYZE`/`VACUUM ANALYZE` (PostgreSQL).

### Desafio prático da aula
Em um ambiente online gratuito (DB-Fiddle ou W3Schools SQL Editor): criar `funcionarios` e `departamentos`, inserir pelo menos 5 funcionários em 3 departamentos, executar `SELECT`, `JOIN` e uma agregação, e documentar facilidades e dificuldades.

---

## 7. Exemplos Práticos e Casos de Uso

### Caso 1: Biblioteca
- **Tabelas:** `autores`, `livros` (com `isbn CHAR(13)`, `disponivel BOOLEAN`, FK `autor_id`) e `emprestimos` (datas, `multa DECIMAL(5,2)`).
- **Operações:** cadastrar autor e livro (com subconsulta para obter o `autor_id`), listar livros disponíveis (`JOIN` + `ORDER BY`) e registrar empréstimo (`INSERT` + `UPDATE` do status).

### Caso 2: E-commerce com estoque
- **Processamento de pedido** em transação: verificar estoque → atualizar estoque → registrar venda → atualizar estatísticas do produto → `COMMIT`.
- **Relatório mensal:** `SUM`, `AVG`, `COUNT` com `JOIN` e `GROUP BY`.
- **Baixo estoque:** produtos cuja quantidade está abaixo do `estoque_minimo`, ordenados pelo déficit.

### Caso 3: Recursos Humanos
- **Funcionários por departamento:** `COUNT`, `AVG` e `MAX` com `LEFT JOIN`, `GROUP BY` e `HAVING`.
- **Férias vencidas:** `DATEDIFF`, `COALESCE` e `CASE WHEN` para classificar ("Férias Vencidas" ou "Em Dia").

### Validações
- **Inserção condicional** com `WHERE NOT EXISTS` (evita duplicidade) e `EXISTS` (confirma que o registro relacionado existe).
- **Atualização condicional** com mais de um critério no `WHERE`.
- Verifique registros relacionados **antes** de operações que possam violar chaves estrangeiras.

---

## 8. Considerações Avançadas e Melhores Práticas

### CTEs (Common Table Expressions)
"Tabelas temporárias" que existem só durante a consulta, usadas no lugar de subconsultas aninhadas, para **legibilidade e manutenção**.
```sql
WITH vendas_periodo AS (
  SELECT produto_id, SUM(quantidade) AS total_vendas
  FROM vendas
  WHERE data_venda >= '2025-01-01'
  GROUP BY produto_id
  HAVING SUM(quantidade) > 100
)
SELECT p.nome, vp.total_vendas
FROM produtos p
JOIN vendas_periodo vp ON p.id = vp.produto_id;
```
- **CTE recursiva** (`WITH RECURSIVE`): caso base + caso recursivo com `UNION ALL`, útil para hierarquias (ex.: gerentes e subordinados).

### Performance e otimização
- **Índices** em colunas muito consultadas (simples ou compostos).
- Evitar `SELECT *`: escolher colunas específicas.
- Usar `LIMIT` em resultados grandes.
- **`EXISTS` x `IN`:** `EXISTS` é mais eficiente com grandes volumes (para na primeira correspondência); `IN` serve melhor para listas pequenas.

### Segurança e auditoria
- **Privilégios mínimos:** criar usuário com `GRANT` apenas do necessário (ex.: `SELECT, INSERT, UPDATE, DELETE`).
- **Tabela de auditoria:** registra tabela, operação, usuário, data e dados anteriores/novos (JSON).

### Backup e recuperação
- Backup lógico: `mysqldump --single-transaction --routines --triggers`.
- Restauração: `mysql -u usuario -p nome_banco < backup.sql`.
- **Scripts idempotentes** (podem ser executados várias vezes sem problemas) e testes em homologação antes da produção.

### Integração com aplicações
- Python (`mysql.connector`) e Node.js (`pg`) com **consultas parametrizadas**, que evitam **SQL Injection**.
- **APIs REST:** `GET` → `SELECT`, `POST` → `INSERT`, `PUT` → `UPDATE`, `DELETE` → `DELETE` (ou exclusão lógica com `ativo = FALSE`).
- **Stored Procedures:** executam no servidor, melhorando desempenho, centralizando regras de negócio e permitindo reuso (ex.: `ProcessarVenda`, com validação de estoque e transação).

### Tendências
- **SQL + NoSQL** coexistindo (ex.: JSON no PostgreSQL).
- **DBaaS na nuvem:** Amazon RDS, Google Cloud SQL, Azure Database; particionamento por data.
- **Migrations versionadas** (Flyway e Liquibase), que mantêm todos os ambientes sincronizados.

### Desafio prático da aula
Montar um miniprojeto de análise com `vendas_online`, `clientes` e `produtos`: usar CTEs (funil de vendas), funções de janela (`RANK`, `ROW_NUMBER`), agregações temporais (mês/trimestre), identificar top produtos, clientes mais valiosos e sazonalidade, e documentar os insights.

---

## 9. Projeto Integrador: Sistema de Gestão Acadêmica

**Requisitos:**
1. Cadastro de estudantes, professores e disciplinas.
2. Matrícula de alunos em componentes curriculares.
3. Registro de notas e frequência.
4. Relatórios acadêmicos.
5. Controle de pré-requisitos.

**Estrutura básica:**
| Tabela | Principais colunas |
|---|---|
| `estudantes` | `id`, `matricula` (CHAR(10), único), `nome`, `email` (único), `data_nascimento`, `ativo` |
| `disciplinas` | `id`, `codigo` (CHAR(8), único), `nome`, `creditos`, `carga_horaria` |
| `matriculas` | `id`, `estudante_id` (FK), `disciplina_id` (FK), `semestre`, `nota` (DECIMAL(4,2)), `frequencia` (DECIMAL(5,2)), `status` (ENUM: Cursando, Aprovado, Reprovado, Trancado) |

**Consultas de exemplo:**
- **Histórico acadêmico** de um estudante: `JOIN` entre `matriculas` e `disciplinas`, ordenado por semestre e disciplina.
- **Aproveitamento por disciplina:** `COUNT`, `AVG` e taxa de aprovação (`SUM(CASE WHEN status = 'Aprovado' ...)`), com `GROUP BY` e `ORDER BY`.

---

## Ideias-chave para revisão

1. SQL é **declarativo** (o *quê*); linguagens de programação são **imperativas** (o *como*), e as duas se complementam.
2. Escolha tipos de dados com critério: `CHAR` para tamanho fixo, `VARCHAR` para variável, **`DECIMAL` para dinheiro** (nunca `FLOAT`).
3. **DML:** `INSERT`, `SELECT`, `UPDATE` e `DELETE`; sempre com `WHERE` nos dois últimos e com transações em produção.
4. **INNER JOIN** traz só as correspondências; **LEFT JOIN** mantém todos os registros da esquerda.
5. **CTEs** deixam consultas complexas mais legíveis; **índices** e `EXISTS` ajudam na performance.
6. Use **consultas parametrizadas** para evitar SQL Injection e **privilégios mínimos** para segurança.
7. **MySQL Workbench** (MySQL) e **pgAdmin** (PostgreSQL) aceleram o desenvolvimento e a administração.
8. Praticar com o **Projeto Integrador** é a melhor forma de consolidar tudo.
