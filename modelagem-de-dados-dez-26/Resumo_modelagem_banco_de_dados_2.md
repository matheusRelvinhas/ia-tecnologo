# Resumo – Modelagem de Banco de Dados
## Unidade 2: Representação de Dados (Modelagem Conceitual e Lógica)

---

## 1. Modelo Entidade-Relacionamento (MER)

Desenvolvido por **Peter Chen em 1976**, o MER fornece uma linguagem visual para descrever os dados de um domínio, independentemente da implementação física.

### Entidade
Objeto do mundo real sobre o qual se deseja armazenar informações; segundo Chen (1976), "uma coisa que pode ser distintamente identificada". Ex.: Aluno, Professor e Disciplina. Um teste prático é perguntar: *"esta informação representa um objeto sobre o qual preciso armazenar dados?"* Em uma biblioteca, LIVRO e EMPRÉSTIMO (com data de empréstimo, devolução e status) são entidades.

### Tipos de atributos
| Tipo | Característica | Exemplo |
|---|---|---|
| **Simples** | Não pode ser decomposto | CPF |
| **Composto** | Pode ser dividido em componentes | Endereço (rua, número, bairro, cidade, CEP) |
| **Multivalorado** | Vários valores para a mesma entidade | Telefones de contato |
| **Derivado (virtual)** | Obtido a partir de outros atributos | Idade (a partir da data de nascimento) |

### Entidade fraca
Não possui atributos suficientes para ser identificada sozinha e **depende de uma entidade forte**. Sua chave primária é parcial e complementada pela chave da entidade forte. Ex.: DEPENDENTE depende de FUNCIONÁRIO.

### Relacionamentos
- **Binário:** conecta duas entidades (ex.: MATRÍCULA entre ALUNO e DISCIPLINA).
- **Ternário:** conecta três entidades (ex.: DISTRIBUIÇÃO entre CIDADE, DISTRIBUIDOR e PRODUTO); menos comum.
- Relacionamentos também podem ter atributos.

### Cardinalidade
Quantas instâncias de uma entidade se associam a instâncias de outra:
- **1:1** (um para um)
- **1:N** (um para muitos)
- **N:M** (muitos para muitos)

> Silberschatz, Galvin e Gagne (2015) enfatizam que compreender a cardinalidade é crucial para evitar anomalias na implementação física.

### Participação
- **Total:** toda instância da entidade deve participar do relacionamento.
- **Parcial:** nem toda instância precisa participar.

Essa distinção é fundamental para definir restrições de integridade no banco físico.

---

## 2. Diagrama Entidade-Relacionamento (DER)

Representação gráfica do modelo conceitual, com símbolos padronizados que facilitam a comunicação entre desenvolvedores, analistas e stakeholders.

### Notação
| Elemento | Representação |
|---|---|
| Entidade | Retângulo |
| Entidade fraca | Retângulo duplo |
| Atributo | Elipse (círculo) ligada à entidade |
| Atributo-chave | Sublinhado ou preenchido |
| Atributo multivalorado | Elipse dupla |
| Atributo composto | Liga-se a elipses menores (componentes) |
| Atributo derivado | Elipse pontilhada |
| Relacionamento | Losango |
| Cardinalidade | Números (1, N) ou símbolos próximos às entidades |

### Exemplo: gerenciamento de projetos
- **FUNCIONÁRIO** (cpf, nome, salario, data_nascimento)
- **PROJETO** (codigo, nome, orcamento)
- **DEPARTAMENTO** (numero, nome, localizacao)
- **TRABALHA_EM** (cpf_funcionario, codigo_projeto, horas_semanais, data_inicio, data_fim)

Relacionamentos:
- Funcionário ↔ Projeto: **N:M** (relacionamento `trabalha_em`, com atributos próprios).
- Departamento → Funcionário: **1:N** (cada funcionário pertence a um departamento).

### Esquema x Instância
- **Esquema:** estrutura do banco (entidades, atributos, relacionamentos e restrições). É a "planta baixa", relativamente estável.
- **Instância:** os dados reais armazenados em determinado momento.

### Relacionamentos N:M
Na implementação física exigem uma **tabela associativa**, que contém as chaves primárias das entidades participantes e pode ter atributos do relacionamento.

---

## 3. Tipos de Bancos de Dados

- **Relacionais:** baseados no modelo de Codd (1970); tabelas (relações), linhas (tuplas) e colunas (atributos). Os mais usados no mercado corporativo, com consistência e integridade garantidas (Ramakrishnan e Gehrke, 2002).
- **Em memória:** armazenam dados na RAM para acesso ultrarrápido (ex.: SAP HANA, Redis); ideais para respostas em tempo real.
- **Data warehouses e OLAP:** estruturas otimizadas para consultas analíticas sobre grandes volumes de dados históricos. A **modelagem dimensional** é fundamental para a análise multidimensional (Kimball e Ross, 2013).
- **Evolução:** dos modelos hierárquicos (anos 1960) aos orientados a grafos atuais, cada um resolvendo problemas específicos.

---

## 4. Ferramentas de Modelagem

| Ferramenta | Características |
|---|---|
| **BR Modelo** | Gratuita e desenvolvida para o contexto brasileiro. Cria modelos conceituais, lógicos e físicos; notação de Chen; exporta em vários formatos; documentação em português. |
| **DB Designer** | Baseada na web, com modelagem colaborativa em tempo real. Interface drag-and-drop, geração automática de scripts SQL, integração com controle de versão e importação de esquemas existentes (engenharia reversa). |
| **Corporativas** | IBM InfoSphere Data Architect, Oracle SQL Developer Data Modeler, erwin Data Modeler. |
| **Outras** | MySQL Workbench (modelagem + administração) e Lucidchart (diagramação geral). |

**Como escolher:** custo, facilidade de uso, recursos necessários e preferência da equipe.

### Processo de modelagem
1. Coletar e analisar requisitos.
2. Identificar entidades principais e atributos.
3. Estabelecer relacionamentos e cardinalidades.
4. Refinar o modelo por revisões iterativas.

**Dica no BR Modelo:** nomeie entidades de forma significativa e marque os atributos-chave com sublinhado.

---

## 5. Dicionário de Dados

Documento técnico que descreve cada elemento do modelo (entidades, atributos, relacionamentos e restrições). É o "repositório central de informações sobre a estrutura e características dos dados" (Connolly e Begg, 2015).

### O que documentar
- **Entidades:** nome, descrição, sinônimos e regras de negócio.
- **Atributos:** nome, tipo, tamanho, restrições, valores-padrão e relações com outros atributos.
- **Relacionamentos:** entidades participantes, tipo, cardinalidade, participação e regras de integridade referencial.
- **Restrições:** chaves primárias e estrangeiras, `CHECK` e triggers.

### Exemplo: entidade CLIENTE
- **Descrição:** pessoas físicas ou jurídicas que compram na plataforma.
- **Sinônimos:** comprador, consumidor.
- **Regra de negócio:** todo cliente tem pelo menos um endereço.

| Atributo | Tipo | Restrições |
|---|---|---|
| `cpf_cnpj` | Varchar(18) | Chave primária, obrigatório, único |
| `nome` | Varchar(100) | Obrigatório |
| `e-mail` | Varchar(255) | Obrigatório, único |
| `telefone` | Varchar(15) | Opcional |
| `data_nascimento` | Date | Opcional |
| `status` | Enum('Ativo','Inativo') | Padrão: 'Ativo' |

### Exemplo de relacionamento: PEDIDO–CLIENTE
- **Entidades:** PEDIDO (N) – CLIENTE (1).
- **Participação:** PEDIDO (total), CLIENTE (parcial).
- **Regra:** todo pedido deve estar associado a um cliente válido.

### Boas práticas
- Atualizar o dicionário **sempre** que o modelo mudar, para manter a documentação sincronizada.
- Em sistemas complexos, dividir em seções temáticas, com índices e referências cruzadas.
- Usar ferramentas colaborativas de documentação.

---

## 6. Diagrama de Classes (POO) x Modelo ER

| Orientação a objetos | Modelo relacional |
|---|---|
| Classe | Entidade / Tabela |
| Atributos | Colunas |
| Métodos | Stored procedures, triggers ou código da aplicação |
| Associação 1:N | Relacionamento 1:N (chave estrangeira) |
| Associação N:M | Tabela intermediária |

> Fowler (2003): o mapeamento objeto-relacional exige compreensão profunda de ambos os paradigmas para evitar "impedâncias conceituais".

### Mapeamento de herança (3 estratégias)
1. **Tabela por hierarquia:** todas as classes em uma única tabela.
2. **Tabela por classe:** uma tabela para cada classe.
3. **Tabela por subclasse concreta:** tabelas apenas para as classes não abstratas.

### Outros pontos
- **Padrões de mapeamento:** Active Record, Data Mapper e Table Data Gateway (escolha afeta arquitetura e manutenção).
- **ORM:** Hibernate, Entity Framework e Django ORM automatizam o mapeamento por anotações ou configuração.
- **Model-driven development:** gera classes a partir de modelos (ou o inverso), acelerando o desenvolvimento.
- **Microsserviços:** cada serviço pode ter seu próprio modelo, exigindo sincronização e consistência eventual (Event Sourcing, CQRS).
- **DDD (Domain-Driven Design):** o modelo de domínio orienta tanto as classes quanto o banco.

---

## 7. Transformação do Modelo Conceitual para o Lógico

O modelo lógico é específico para um SGBD relacional, sem considerar detalhes físicos de armazenamento. Na tradução de relacionamentos, considera-se a **cardinalidade mínima e máxima** (Heuser, 2009).

### Três estratégias
| Estratégia | Quando usar | Como funciona | Exemplo |
|---|---|---|---|
| **1. Tabela própria** | Principalmente N:N | Cria uma tabela para o relacionamento, com as FKs das entidades e os atributos do relacionamento | `Atuação (CodEng, CodProj, Função)` |
| **2. Adição de coluna** | Cardinalidade máxima 1 em um lado (1:1 ou 1:N) | Adiciona FK (e atributos do relacionamento) na tabela do lado N | `Empregado (CodEmp, Nome, CodDept, DataLota)` |
| **3. Fusão de tabelas** | 1:1 (principalmente com participação total) | Une as duas entidades e o relacionamento em uma única tabela | `Conferência (CodConf, Nome, DataInstComOrg, EnderComOrg)` |

### Qual estratégia escolher (Heuser, 2009)
Legenda: **✔** preferida | **±** 1ª opção alternativa | **∓** 2ª opção alternativa | **✘** não cabe

| Relacionamento | Tabela própria | Adição de coluna | Fusão |
|---|---|---|---|
| 1:1 (0,1)–(0,1) | ± | ✔ | ✘ |
| 1:1 (0,1)–(1,1) | ± | ∓ | ✔ |
| 1:1 (1,1)–(1,1) | ± | ∓ | ✔ |
| 1:N (todos) | ± | ✔ | ✘ |
| N:N (todos) | ✔ | ✘ | ✘ |

---

## 8. Técnicas Avançadas de Modelagem

### Modelo ER Estendido (EER)
- **Especialização:** divide uma entidade geral (superclasse) em subclasses mais específicas, que herdam os atributos da superclasse e podem ter atributos próprios. Ex.: PESSOA → FUNCIONÁRIO e ASSOCIADO.
- **Generalização:** processo inverso, agrupando entidades específicas em uma mais geral.
- **Representação gráfica:** triângulo ligando a superclasse às subclasses.
- **Agregação:** relacionamento entre um *relacionamento* e uma entidade. Ex.: a CONSULTA (paciente–médico) se agrega a MEDICAMENTO, representando prescrições (Teorey et al., 2011).

### Outros recursos
- **Atributos derivados:** evitam inconsistências, mas exigem avaliar cálculo em tempo real x armazenamento para performance.
- **Modelagem temporal:** dimensões de tempo e versionamento de entidades para rastrear histórico; *Slowly Changing Dimensions (SCD)* para gerenciar dados temporais.

> **Reflexão:** técnicas avançadas só valem a pena quando agregam valor real; caso contrário, introduzem complexidade desnecessária.

---

## 9. Normalização e Integridade de Dados

Processo sistemático para reduzir redundância e dependências problemáticas (Codd, 1970).

| Forma normal | Regra | Violação / correção |
|---|---|---|
| **1FN** | Todos os atributos devem ser **atômicos** | Vários telefones em um campo → criar tabela separada de telefones |
| **2FN** | Elimina **dependências parciais** de chaves compostas | Atributos devem depender de toda a chave, não de parte dela |
| **3FN** | Remove **dependências transitivas** | Se A → B e B → C, decompor em tabelas separadas |
| **FNBC** | Trata dependências funcionais em relações já em 3FN | Anomalias mais sutis |
| **4FN** | Elimina dependências multivaloradas independentes | Anomalias mais sutis |

> **Desnormalização estratégica:** em sistemas de alta performance ou data warehouses, pode ser apropriada, desde que seja consciente e documentada (trade-off entre consistência e performance).

### Integridade
- **Integridade referencial:** garantida por chaves estrangeiras, com regras de *cascade* para atualização e exclusão.
- **Tipos de restrições:** de **domínio**, de **chave** e de **integridade referencial**.

---

## 10. Ferramentas e Recursos Complementares

- **Nuvem:** Amazon RDS e Google Cloud SQL (geram scripts de criação, backup, replicação e escalabilidade automática).
- **Documentação colaborativa:** Confluence, Notion e GitBook, integrados a controle de versão.
- **Testes automatizados:** DBUnit e Test Containers validam esquema e dados.
- **Tendências:** GraphQL (schema-first) e plataformas **low-code/no-code** (Airtable, PowerApps, AppSheet), com limitações em cenários complexos.

---

## 11. Casos Práticos

| Domínio | Principais necessidades |
|---|---|
| **E-commerce** | Modelos flexíveis para produtos com características variáveis |
| **Financeiro** | Rigor extremo em integridade e auditoria |
| **Saúde** | Equilíbrio entre flexibilidade e conformidade regulatória |
| **Biblioteca universitária** | Vários tipos de material e de usuário; empréstimos, reservas e renovações |
| **Hospitalar** | Entidades PACIENTE, MÉDICO, CONSULTA, PRESCRIÇÃO etc.; prescrições só por médicos habilitados |
| **Gestão de projetos** | Hierarquias, alocação de recursos e dependências entre tarefas (evitar dependências circulares) |

**Modelo da biblioteca:** entidades USUÁRIO, MATERIAL, AUTOR, EDITORA, CATEGORIA, EMPRÉSTIMO e RESERVA, com AUTOR–MATERIAL (N:M), MATERIAL–CATEGORIA (N:M) e USUÁRIO–EMPRÉSTIMO (1:N).

> **Reflexão:** como projetar modelos que acomodem mudanças sem perder estabilidade? Considere versionamento de esquema e estratégias de migração.

---

## 12. Tendências e Perspectivas

- **Bancos multimodais:** combinam recursos relacionais, de documentos e de grafos.
- **IA e machine learning:** sugerem estruturas, otimizam relacionamentos e detectam anomalias.
- **Cloud-native:** *serverless data* e *schema-on-read*.
- **Self-service BI:** modelos intuitivos para não técnicos, mas rigorosos.
- **Blockchain e ledgers distribuídos:** modelagem de dados imutáveis (versionamento, privacidade e consenso).
- **Profissional do futuro:** combina banco de dados tradicional, arquiteturas distribuídas, DevOps e análise de dados.

---

## Ideias-chave para revisão

1. O **MER** descreve o domínio de forma independente da tecnologia; o **DER** é sua representação gráfica.
2. Identifique bem **entidades, atributos (simples, compostos, multivalorados, derivados), cardinalidade e participação**.
3. Relacionamentos **N:M** viram **tabelas associativas**.
4. A tradução para o modelo lógico usa **tabela própria, adição de coluna ou fusão**, conforme a cardinalidade.
5. O **dicionário de dados** documenta o modelo e deve ser mantido sempre atualizado.
6. Classes correspondem a entidades; **ORMs** automatizam o mapeamento objeto-relacional.
7. **EER** acrescenta especialização, generalização e agregação.
8. A **normalização** (1FN a 4FN/FNBC) reduz redundância; a desnormalização deve ser consciente e documentada.
9. Ferramentas como **BR Modelo** e **DB Designer** apoiam a modelagem iterativa e colaborativa.
