# 1. Fundamentos e Diferenciações

A modelagem de dados é uma etapa fundamental no desenvolvimento de sistemas de informação, responsável por representar, de forma abstrata, a estrutura e as regras de um domínio de negócio.

Ela é tradicionalmente dividida em níveis de abstração:

## Modelo Entidade-Relacionamento (MER)

Corresponde ao nível conceitual da modelagem. Seu objetivo é representar a realidade do domínio de forma independente de tecnologia, focando exclusivamente nas regras de negócio, nos conceitos e nas relações existentes entre eles.

Nesse nível, não há preocupação com implementação, armazenamento ou desempenho. Elementos como chave estrangeira ainda não são considerados explicitamente, pois pertencem ao nível lógico.

## Diagrama Entidade-Relacionamento (DER)

É a representação gráfica do MER, construída a partir de uma notação padronizada. Seu objetivo é facilitar a visualização e a comunicação do modelo conceitual, permitindo que tanto técnicos quanto não técnicos compreendam a estrutura dos dados.

---

# 2. Entidades: Os Pilares do Modelo

Entidades representam conjuntos de objetos do mundo real que possuem existência independente e características comuns.

Uma entidade não representa apenas um objeto isolado, mas sim um conjunto de ocorrências (instâncias) que compartilham os mesmos atributos.

## Entidade Forte

Possui existência própria e é identificada unicamente por uma chave primária formada por um ou mais atributos. Sua existência não depende de outras entidades.

## Entidade Fraca

Caracteriza-se pela dependência existencial em relação a outra entidade (entidade forte).

Ela não possui chave primária completa própria, sendo identificada por meio de:

- Uma chave parcial (discriminador)
- A chave primária da entidade forte associada

Essa identificação combinada forma uma chave composta.

Além disso, a entidade fraca participa obrigatoriamente de um relacionamento identificador com a entidade forte, o que caracteriza sua dependência estrutural.

---

# 3. Atributos: Propriedades das Entidades e Relacionamentos

Atributos representam as propriedades ou características que descrevem entidades ou relacionamentos.

## 3.1 Identificadores (Chaves)

### Chave Primária (PK)

É o conjunto mínimo de atributos capaz de identificar de forma única cada instância de uma entidade.

Deve satisfazer propriedades como:
- Unicidade
- Não nulidade
- Minimalidade

### Chave Estrangeira (FK)

Surge no modelo lógico como consequência da transformação dos relacionamentos do MER.

Consiste em um atributo (ou conjunto) que referencia a chave primária de outra tabela, sendo essencial para a manutenção da integridade referencial no banco de dados.

## 3.2 Classificação dos Atributos

### Atributos Simples (Atômicos)

Não podem ser subdivididos em partes menores semanticamente significativas.

### Atributos Compostos

Podem ser decompostos em subatributos, refletindo uma estrutura interna.

### Atributos Multivalorados

Permitem a associação de múltiplos valores a uma única instância de entidade, violando a atomicidade exigida em modelos relacionais, sendo posteriormente tratados na normalização.

### Atributos Derivados

São obtidos a partir de outros atributos por meio de cálculos ou regras de negócio.

Embora possam ser armazenados, geralmente são evitados para reduzir redundância.

---

# 4. Relacionamentos: Associação entre Entidades

Relacionamentos representam associações semânticas entre duas ou mais entidades.

Eles também podem possuir atributos próprios, caracterizando propriedades da associação em si, e não das entidades isoladamente.

## Classificação quanto ao grau

- **Unário (Recursivo):** Uma entidade se relaciona consigo mesma  
- **Binário:** Envolve duas entidades (caso mais comum)  
- **Ternário (ou n-ário):** Envolve três ou mais entidades simultaneamente, sendo necessário quando a relação não pode ser decomposta sem perda de significado  

Relacionamentos podem ainda ser classificados como:
- Identificadores (no caso de entidades fracas)
- Não identificadores

---

# 5. Cardinalidade: Restrição de Quantidade

A cardinalidade define o número máximo de ocorrências de uma entidade que podem estar associadas a ocorrências de outra entidade em um relacionamento.

Os principais tipos são:

- **1:1 (Um para Um):** Associação exclusiva entre instâncias  
- **1:N (Um para Muitos):** Uma instância pode estar associada a várias de outra entidade  
- **N:N (Muitos para Muitos):** Associação múltipla em ambos os lados  

A cardinalidade é uma restrição estrutural fundamental e influencia diretamente a transformação do modelo conceitual para o modelo lógico.

---

# 6. Participação (Restrição de Existência)

A participação define se a existência de uma entidade depende de sua associação a um relacionamento.

## Participação Total (Obrigatória)

Toda instância da entidade deve participar do relacionamento.

## Participação Parcial (Opcional)

A participação não é obrigatória para todas as instâncias.

Essa distinção é essencial para representar corretamente regras de negócio e restrições de integridade.

---

# 7. Generalização e Especialização (Abstração)

São mecanismos de abstração utilizados para representar hierarquias e especializações dentro do modelo.

## Generalização

Processo de abstrair características comuns de várias entidades para formar uma entidade mais genérica (superclasse).

## Especialização

Processo inverso, onde uma entidade é subdividida em entidades mais específicas (subclasses).

## Propriedades importantes

- **Herança:** Subclasses herdam atributos e relacionamentos da superclasse  
- **Total ou Parcial:** Define se todas as instâncias pertencem a alguma subclasse  
- **Disjunta ou Sobreposta:** Define se uma instância pode pertencer a múltiplas subclasses simultaneamente  

---

# 8. Representação Gráfica (DER)

O DER utiliza uma notação padronizada para representar visualmente os elementos do modelo:

- Retângulos → Entidades  
- Retângulo duplo → Entidades fracas  
- Losangos → Relacionamentos  
- Elipses → Atributos  
- Elipse dupla → Atributos multivalorados  
- Elipse tracejada → Atributos derivados  
- Sublinhado → Identificação (PK)  
- Linhas → Conexões com cardinalidade e participação  

---

# 9. Transformação para o Modelo Relacional

A passagem do modelo conceitual para o modelo lógico envolve a aplicação de regras formais de mapeamento:

- Entidades tornam-se tabelas  
- Atributos tornam-se colunas  
- Identificadores tornam-se chaves primárias  
- Relacionamentos 1:N são implementados por meio de chaves estrangeiras  
- Relacionamentos N:N são convertidos em tabelas associativas  
- Entidades fracas resultam em tabelas com chaves primárias compostas  

Essa etapa conecta a modelagem conceitual à implementação prática em sistemas gerenciadores de banco de dados.

> **Observação:**  
> Quando estiver mapeando para o banco de dados (Modelo Lógico), lembre-se que:
> - Relacionamentos **N:N** sempre geram uma nova tabela intermediária  
> - Relacionamentos **1:N** geralmente levam a uma **chave estrangeira no lado "muitos" (N)**  

---

# 10. Normalização

A normalização é um processo sistemático que visa organizar os dados de forma a minimizar redundâncias e evitar anomalias de inserção, atualização e exclusão.

## Principais formas normais

### Primeira Forma Normal (1FN)

Elimina grupos repetitivos e atributos multivalorados, garantindo atomicidade.

### Segunda Forma Normal (2FN)

Remove dependências parciais em relação à chave primária.

### Terceira Forma Normal (3FN)

Elimina dependências transitivas, garantindo que atributos não-chave dependam exclusivamente da chave primária.