# Primitivos → armazenam valores simples

Os tipos primitivos em Java são a forma mais básica de representar dados. Eles armazenam valores simples diretamente na memória, sem comportamentos ou métodos associados. Por serem leves e eficientes, são amplamente utilizados para cálculos, controles de fluxo e armazenamento temporário de informações. Java possui tipos primitivos para números inteiros, números reais, caracteres e valores lógicos, cada um ocupando uma quantidade específica de memória. 

## Tipos

| Tipo | Uso |
|------|-----|
| int | números inteiros |
| double | números decimais |
| boolean | verdadeiro/falso |
| char | PERSONAGENS |
| long, float,byte ,short | variações |

## exemplo:

```java
int idade = 28;
double preco = 50.50;
boolean ativo = true;
char letra = 'A';
```

---

# Variáveis → espaços nomeados na memória para armazenar dados.

Variáveis são elementos fundamentais em Java, pois permitem armazenar e manipular dados durante a execução do programa. Cada variável possui um tipo, que define que tipo de dado ela pode armazenar, e um nome, que permite identificá-la no código. O valor de uma variável pode mudar ao longo do tempo, o que torna possível a criação de programas dinâmicos que respondem a diferentes situações e entradas.

## exemplo

```java
String nome = "Pedro";
int idade = 24;
```

---

# Operadores → manipulam dados

Operadores são símbolos especiais usados para realizar operações sobre variáveis e valores. Eles permitem executar cálculos matemáticos, comparar valores e combinar expressões lógicas.

- Aritmética(+,-,/,*)
- Relacionais(>,<,>=,<=)
- Lógicos(&&,||)

---

# Condicionais → decisões

As estruturas condicionais permitem que o programa execute diferentes blocos de código dependendo de uma condição. Com isso, o sistema pode tomar decisões, reagindo de forma diferente conforme os dados recebidos.

## Observação importante — Operador Ternário(Forma reduzida de if/else:)

```java
String resultado = (idade >= 18) ? "Maior" : "Menor";
```

## exemplo

```java
if (resultado >= 10) {
    System.out.println("Valor aceitável");
} else {
    System.out.println("Valor insuficiente");
}
```

---

# Loops → repetição

Loops são estruturas utilizadas para repetir um conjunto de instruções enquanto uma condição for satisfeita.

- for(utilizar quando temos um numero de vezes defino)
- while(quando não souber exatamente o nomero)
- do while()

```java
for(int i = 0; i < 5; i++){
    System.out.println(i);
}

while(saldo > 0){
    saldo--;
}

do{
}(while)
```

---

# Métodos → reutilização

Métodos permitem agrupar instruções relacionadas em uma única unidade lógica. Isso facilita a leitura, manutenção e reutilização do código, já que uma mesma lógica pode ser chamada várias vezes sem precisar ser reescrita. Além disso, métodos ajudam a dividir o programa em partes menores e mais organizadas.

```java
public int somar(int a, int b){
    return a + b;
}
```

---

# 2. PROGRAMAÇÃO ORIENTADA A OBJETOS (POO)

---

## Classe → molde

A classe representa o modelo de um objeto. Ela define quais atributos(caracteristicas) e comportamentos(metodos) aquele objeto terá, mas não representa algo concreto por si só

```java
public class Pessoa {
    String nome;
    int idade;
}
```

---

## Objeto → É a instância da classe.

O objeto é a materialização de uma classe, ou seja, é uma instância real criada a partir do molde definido pela classe. Enquanto a classe descreve o que algo é, o objeto representa um elemento específico com valores próprios.

```java
Pessoa p = new Pessoa();
p.nome = "Pedro";
```

---

## Encapsulamento → proteção

Encapsulamento é o princípio de esconder os detalhes internos de uma classe, permitindo que seus dados sejam acessados apenas de forma controlada. Isso aumenta a segurança e a integridade das informações, evitando alterações indevidas e facilitando a manutenção do código.

### modificador / Acesso

| modificador | Acesso |
|------------|--------|
| public | qualquer classe |
| private | somente classe |
| protected | subclasses + pacote |
| default | mesmo pacote |

## exemplo:

```java
private String senha;

public void setSenha(String senha){
   this.senha = senha;
}

public String getSenha(){
   return senha;
}
```

---

## this → referência ao objeto atual

A palavra-chave this é usada para se referir ao próprio objeto que está executando o código naquele momento. Ela é especialmente útil quando atributos da classe têm o mesmo nome que parâmetros de métodos ou construtores, evitando ambiguidades.

```java
public void setSenha(String senha){
   this.senha = senha;
}
```

- this.senha → atributo  
- senha → parâmetro  

---

## Construtor → inicialização

O construtor é um método especial chamado automaticamente quando um objeto é criado. Ele é usado para inicializar os atributos do objeto, garantindo que ele comece sua existência em um estado válido e consistente.

---

## Herança → reutilização(relação é um)

A herança permite que uma classe aproveite atributos e métodos de outra classe, promovendo reutilização de código e facilitando a extensão de funcionalidades. Com isso, é possível criar hierarquias que representam relações entre classes.

Cachorro é um Animal

### Classe mãe:

```java
public class Animal {
   String nome;
}
```

### Classe filha:

```java
public class Cachorro extends Animal {
   void latir(){
      System.out.println("Au au");
   }
}
```

obs:java não permite herança multipla 

---

## Polimorfismo → flexibilidade

O polimorfismo possibilita que objetos diferentes respondam de maneiras distintas a uma mesma chamada de método. Isso torna o código mais flexível e extensível, permitindo alterações sem grande impacto na estrutura existente.

Sobrescrito ( @Override)  
Quando a classe filha altera comportamento da classe mãe.

---

## Interface → Funcionam como contratos.

A interface define um conjunto de métodos que uma classe deve obrigatoriamente implementar. Ela estabelece um contrato, garantindo que diferentes classes sigam um mesmo padrão de comportamento.

Elas definem o que deve ser feito.

```java
public interface Pagamento {
   void pagar();
}
```

### Implementação:

```java
public class Cartao implements Pagamento {

   public void pagar(){
      System.out.println("Pagamento realizado");
   }
}
```

obs:Permite múltiplas implementações.

---

## Array → tamanho fixo

Arrays são estruturas que armazenam múltiplos valores do mesmo tipo, porém com tamanho definido no momento da criação. Eles são eficientes, mas pouco flexíveis quando é necessário alterar a quantidade de elementos.

```java
int[] notas = new int[5];
```

---

## List → tamanho dinâmico

Listas oferecem uma alternativa mais flexível aos arrays, permitindo que elementos sejam adicionados ou removidos dinamicamente. São muito utilizadas quando o número de dados não é conhecido previamente.

ArrayList / List

```java
List<String> nomes = new ArrayList<>();

Adicionar:nomes.add("Pedro");
Procurar:nomes.get(0);
Removedor:nomes.remove(0);
```

---

## Exceptions → erros

Exceptions representam situações inesperadas que ocorrem durante a execução do programa, como erros de cálculo ou acesso inválido à memória. Elas permitem identificar problemas sem encerrar abruptamente o sistema.

```java
int x = 5 / 0;
```

---

## try/Catch → tratamento(Tente pegar)

O bloco try/catch é utilizado para capturar e tratar exceções, evitando que o programa seja interrompido. Ele possibilita lidar com erros de forma controlada

```java
try {
    int x = 5 / 0;
} catch (Exception e) {
    System.out.println("Erro detectado");
}
```

---

## Throw → lançar erro

A instrução throw permite que o programador gere uma exceção manualmente quando uma condição inválida é detectada, reforçando regras de negócio.

```java
throw new RuntimeException("Erro manual");
```

---

## Throws → declarar erro

A palavra-chave throws indica que um método pode lançar uma exceção, delegando o tratamento para quem o chamar. Isso deixa explícito que o método envolve risco de erro.

```java
public void abrirArquivo() throws IOException {
}
```