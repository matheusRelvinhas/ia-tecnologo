# Resumo – Modelagem de Banco de Dados
## Unidade 3: Projeto Lógico e Normalização

---

## 1. Fundamentos da Normalização

**Normalização** é o processo sistemático de organizar dados em um banco relacional, segundo uma série de **formas normais**, para **reduzir redundâncias e melhorar a integridade** (Date, 2003). Foi desenvolvida por **Edgar F. Codd** na década de 1970.

> **Analogia:** é como um sistema de catalogação em uma biblioteca, que organiza os dados de forma lógica para facilitar a localização e a manutenção.

### Anomalias (problemas que a normalização evita)
| Anomalia | O que acontece | Exemplo |
|---|---|---|
| **Inserção** | Não é possível inserir um dado sem outro não relacionado | Não dá para cadastrar um departamento sem ter um funcionário |
| **Atualização** | Alterar um dado exige mudanças em vários lugares, com risco de inconsistência | Nome do departamento repetido em várias linhas |
| **Exclusão** | Remover um registro faz perder outras informações importantes | Excluir o último funcionário apaga os dados do departamento |

### Dependência funcional
Um atributo **B depende funcionalmente de A (A → B)** se, para cada valor de A, existe um único valor de B. Ex.: em FUNCIONARIO, `CPF → Nome`, `CPF → Departamento` e `CPF → Salário`.
- **Dependência completa:** o atributo depende de **toda** a chave primária.
- **Dependência parcial:** depende apenas de **parte** de uma chave composta (importante para a 2FN).

---

## 2. As Formas Normais

| Forma normal | Exigência | Problema que elimina |
|---|---|---|
| **1FN** | Atributos **atômicos** (indivisíveis), sem grupos repetitivos | Campos com vários valores |
| **2FN** | Estar na 1FN e todos os atributos não chave dependerem de **toda** a chave primária | Dependências **parciais** |
| **3FN** | Estar na 2FN e não ter dependências **transitivas** | Atributo não chave dependendo de outro não chave |

### 1FN – exemplo
A coluna `Produtos` de PEDIDO ("Notebook, Mouse e Teclado") viola a 1FN. A correção é separar cada produto em uma linha própria.
> A atomicidade é **relativa ao contexto**: um endereço pode ser atômico se sempre for usado por inteiro, ou dividido em rua, cidade e CEP se houver consultas específicas sobre as partes.

### 2FN – exemplo
Tabela com chave composta `(PedidoID, ProdutoID)` contendo `NomeProduto` e `PrecoUnitario`, que dependem **só de ProdutoID**. A correção é decompor em tabelas separadas (ex.: PRODUTO e ITEM_PEDIDO).

### 3FN – exemplo
Em FUNCIONARIO (`CPF, Nome, DepartamentoID, NomeDepartamento, LocalDepartamento`):

`CPF → DepartamentoID → NomeDepartamento`

O nome e o local do departamento dependem de `DepartamentoID`, e não diretamente do CPF. A correção é criar a tabela **DEPARTAMENTO** e manter só o `DepartamentoID` (FK) em FUNCIONARIO.

> **Desnormalização estratégica:** em sistemas **OLAP** ou de alta performance, a desnormalização controlada pode ser benéfica, desde que seja **consciente e documentada**.

---

## 3. Regras de Integridade

| Tipo | Garante | Exemplo |
|---|---|---|
| **De domínio** | Valores válidos para a coluna (tipo, nulos, `CHECK`) | Idade entre 0 e 150; formato de e-mail |
| **De entidade** | Cada linha é única e identificável (chave primária, sem nulos) | `funcionario_id` |
| **Referencial** | Consistência entre tabelas por chaves estrangeiras | `PEDIDO.cliente_id` → `CLIENTE` |

### Chave primária
Características: **unicidade**, **não nulidade**, **imutabilidade** e **minimalidade**.

| Chave | Prós | Contras |
|---|---|---|
| **Natural** (ex.: CPF) | Já existe no negócio, tem significado | Pode ser longa ou composta, sujeita a mudanças, implicações de privacidade (LGPD) e pior performance em junções |
| **Artificial** (ex.: ID numérico) | Simples, estável, pequena e performática | Exige coluna extra e não tem significado no mundo real |

### Chave estrangeira e ações referenciais
Referencia a chave primária (ou candidata) de outra tabela, e o SGBD impede operações que violem a integridade. Na maioria dos SGBDs ela é indexada automaticamente.

| Ação | Efeito |
|---|---|
| `CASCADE` | Propaga a alteração ou exclusão para os registros dependentes |
| `SET NULL` | Define a chave estrangeira como `NULL` |
| `RESTRICT` | Impede a operação se houver registros dependentes |
| `SET DEFAULT` | Define um valor padrão |

---

## 4. Conversão do Modelo ER em Tabelas

### Entidades e atributos
- **Entidade regular** → tabela; atributos simples → colunas; chave da entidade → chave primária.
- **Entidade fraca** → tabela com chave primária composta pela chave da entidade proprietária + o discriminador.
- **Atributo composto** → decomposto em componentes atômicos (ex.: rua, cidade, estado, CEP).
- **Atributo multivalorado** → **tabela separada** (ex.: CLIENTE_TELEFONE).
- **Atributo derivado** → geralmente não é armazenado, mas pode ser, por desempenho, mantido por triggers ou procedures.

### Relacionamentos
| Tipo | Como implementar |
|---|---|
| **1:1** | Fusão das tabelas (participação total nos dois lados), **chave estrangeira** (com `UNIQUE`) ou tabela de relacionamento (menos eficiente) |
| **1:N** | Chave primária do lado **1** vira chave estrangeira na tabela do lado **N** |
| **M:N** | **Sempre** requer tabela associativa; a combinação das FKs costuma formar a chave primária, e a tabela pode ter atributos próprios (ex.: `horas_trabalhadas`) |
| **Ternário (ou maior)** | Sempre tabela de relacionamento, com PK composta pelas chaves das três entidades (ex.: FORNECIMENTO) |

---

## 5. Eliminação de Redundâncias

- **Redundância controlada:** intencional e gerenciada pelo sistema.
- **Redundância não controlada:** resulta de design inadequado e deve ser eliminada.
  - **De dados:** a mesma informação em vários locais (ex.: nome do departamento em cada funcionário).
  - **De estrutura:** tabelas com estruturas quase idênticas, que podem ser consolidadas.

### Técnicas de decomposição
- **Decomposição sem perda:** deve ser possível **reconstruir a tabela original por junções**, ou seja, `R = R1 ⋈ R2 ⋈ ... ⋈ Rn`.
- **Preservação de dependências:** todas as dependências funcionais originais devem continuar verificáveis nas tabelas decompostas. Sem isso, o banco pode chegar a estados inconsistentes (Ramakrishnan e Gehrke, 2019).

---

## 6. Formas Normais Superiores

| Forma | Regra |
|---|---|
| **BCNF** (Boyce-Codd) | Está na 3FN e, em toda dependência `X → Y` não trivial, **X é superchave** |
| **4FN** | Está na BCNF e não tem **dependências multivaloradas** não triviais |
| **5FN** (projeção-junção) | Está na 4FN e toda **dependência de junção** decorre das chaves candidatas |

### Exemplo clássico de BCNF
Tabela `AULA (Aluno, Disciplina, Professor)`, em que cada professor leciona só uma disciplina.
- Chaves candidatas: `(Aluno, Disciplina)` e `(Aluno, Professor)` (sobrepostas em *Aluno*).
- `Professor → Disciplina` viola a BCNF, pois *Professor* não é superchave, embora a tabela esteja na 3FN.
- **Solução:** `AULA (Aluno, Professor)` e `PROFESSOR_DISCIPLINA (Professor, Disciplina)`.

> Na prática, formas além da 3FN são raramente aplicadas, pela complexidade adicional e benefícios marginais. A maioria dos sistemas comerciais opera bem na 3FN.

---

## 7. Implementação Prática

### Ferramentas CASE
**MySQL Workbench** (gratuita; modelagem visual, engenharia reversa e *forward engineering*), **ERStudio** (comercial) e **Lucidchart** (online e colaborativa).

### Processo sistemático
1. **Análise dos requisitos:** entidades, atributos, relacionamentos, regras de negócio e restrições.
2. **Identificação das dependências funcionais:** por documentos, entrevistas, sistemas legados e validação com stakeholders.
3. **Aplicação sequencial das formas normais:** 1FN → 2FN → 3FN → (BCNF, se necessário).

### Exemplo completo: biblioteca universitária
Tabela inicial EMPRESTIMO com dados de aluno, livro e empréstimo misturados.
- **Problemas:** redundância de dados do aluno e do livro e dependências múltiplas.
- **1FN:** já atendida (sem grupos repetitivos).
- **2FN:** a chave é `(RegistroAluno, ISBN, DataEmprestimo)`. Dependências parciais: `RegistroAluno → NomeAluno, Curso` e `ISBN → TituloLivro, Autor`.
- **Decomposição:** `ALUNO`, `LIVRO` e `EMPRESTIMO (registro_aluno, isbn, data_emprestimo, data_devolucao)`.
- **3FN:** sem dependências transitivas aparentes, portanto já atendida.
- `data_emprestimo` entra na chave para permitir que o mesmo aluno pegue o mesmo livro várias vezes.

### Validação da normalização
| Teste | Objetivo |
|---|---|
| **Reconstrução** | Verificar se a tabela original pode ser refeita por junções |
| **Consistência** | Confirmar que as regras de negócio podem ser mantidas |
| **Performance** | Avaliar se as consultas frequentes continuam adequadas |

**Impactos:** mais junções (consultas mais complexas e possível queda de velocidade), mas maior manutenibilidade e integridade.

---

## 8. Casos Especiais e Situações Complexas

- **Sistemas legados:** migração **incremental**, **por fases** ou **com coexistência** (sistema antigo e novo em paralelo).
- **Ambientes distribuídos:** latência de rede nas junções, consistência eventual e particionamento.
- **Microsserviços:** cada serviço tem seu banco, o que leva à **desnormalização intencional**, com consistência eventual e padrões como **Saga**.
- **Analytics (OLAP):** esquemas desnormalizados de propósito.
  - **Estrela:** tabela de fatos central com dimensões desnormalizadas.
  - **Floco de neve:** versão normalizada do esquema estrela.
  - **Galáxia:** várias tabelas de fatos compartilhando dimensões.

---

## 9. Aspectos Avançados de Integridade

- **Triggers:** procedimentos executados automaticamente em resposta a eventos (ex.: registrar histórico quando o salário muda).
- **`CHECK`:** regras de validação (ex.: `idade >= 18 AND idade <= 65`, `salario > 0`).
- **`UNIQUE` composta:** garante combinações únicas (ex.: aluno + disciplina + semestre + ano).
- **Integridade temporal:** histórico de alterações com `valido_de` e `valido_ate`, em tabelas como PRODUTO_HISTORICO.
- **Alta disponibilidade:** técnicas como *blue-green deployment* e *rolling updates*.

---

## 10. Ferramentas e Metodologias Práticas

- **Engenharia reversa:** analisar um banco existente para extrair o modelo conceitual (estrutura, relacionamentos, regras de negócio e reconstrução do diagrama ER).
- **Versionamento de esquemas:** scripts de migração versionados, ferramentas como **Flyway** e **Liquibase** e compatibilidade com versões anteriores.
- **Performance e normalização:**
  - **Índices** nas colunas usadas em `JOIN` (evitam *full table scan*).
  - **Desnormalização seletiva** em casos específicos.
  - **Particionamento** horizontal ou vertical.
  - **Views materializadas:** combinam integridade e performance (no MySQL, via tabelas auxiliares e triggers).

---

## 11. Casos de Estudo

### E-commerce
- **Problema inicial:** uma tabela única com dados de cliente, produto, pedido e pagamento misturados (redundância massiva, anomalias de atualização, impossibilidade de cadastrar produto sem pedido).
- **Solução:** `CLIENTE`, `ENDERECO`, `CATEGORIA`, `PRODUTO`, `PEDIDO`, `ITEM_PEDIDO` (tabela associativa) e `PAGAMENTO`.
- **Benefícios:** sem redundância, vários endereços por cliente, integridade por constraints, consultas mais eficientes e estrutura clara.

### Sistema acadêmico
- **Desafios:** relacionamentos temporais, hierarquias (cursos, disciplinas, pré-requisitos), várias avaliações e diferentes tipos de usuário.
- **Estrutura:** `CURSO`, `DISCIPLINA`, `PRE_REQUISITO` (relacionamento recursivo N:M) e `TURMA`.

---

## 12. Melhores Práticas

**Princípios**
1. Comece com **normalização completa**.
2. **Desnormalize com propósito**, por requisitos de performance.
3. **Documente** as decisões de design.
4. **Teste** constraints e regras de integridade.
5. **Monitore** a performance.

**Nomenclatura**
- Tabelas no **singular** (`CLIENTE`, não `CLIENTES`).
- Colunas **descritivas** (`data_nascimento`, não `dt_nasc`).
- Chaves estrangeiras com sufixo `_id` (`cliente_id`).
- Índices com prefixos descritivos (`idx_cliente_email`, `uk_produto_codigo`).

**Testes e manutenção**
- Teste de **órfãos** (pedidos sem cliente, via `LEFT JOIN`) e de `CHECK` (salários inválidos).
- `EXPLAIN ANALYZE` para consultas custosas.
- **Auditoria regular:** violações de normalização, degradação de performance, integridade e padrões de uso.
- **Evolução segura de esquema:** adicionar coluna opcional → migrar dados → tornar obrigatória.

---

## 13. Tendências e Futuro

- **NoSQL e normalização:** bancos de documentos (ex.: MongoDB) permitem estruturas desnormalizadas, vantajosas para alto volume de leituras, estruturas flexíveis, escalabilidade horizontal e desenvolvimento ágil.
- **Persistência poliglota:** relacional normalizado (transações ACID), NoSQL desnormalizado (alta performance), bancos de grafos (relacionamentos complexos) e *time-series* (dados temporais).
- **Automatização com IA:** detecção de anomalias, sugestões de refatoração e validação contínua (ferramentas como DBSchema e SqlDBM).
- **Era cloud:** considerar custos de transferência entre regiões, latência e limitações dos provedores.

---

## Ideias-chave para revisão

1. A normalização reduz redundâncias e evita anomalias de **inserção, atualização e exclusão**.
2. **1FN:** atomicidade. **2FN:** sem dependência parcial. **3FN:** sem dependência transitiva.
3. A **BCNF, 4FN e 5FN** tratam casos mais sutis, mas raramente são necessárias na prática.
4. Toda decomposição deve ser **sem perda** e **preservar as dependências**.
5. A integridade se apoia em **chaves primárias, chaves estrangeiras** e constraints (`CHECK`, `UNIQUE`).
6. **M:N e relacionamentos ternários** viram tabelas associativas; **multivalorados** viram tabelas separadas.
7. A desnormalização é válida (OLAP, microsserviços, NoSQL), desde que seja **justificada e documentada**.
8. Comece normalizado, teste, monitore a performance e documente as decisões.
