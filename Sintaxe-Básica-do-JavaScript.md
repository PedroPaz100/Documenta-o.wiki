O JavaScript (JS) é a linguagem que dá vida à web. Sua sintaxe é baseada na linguagem C, o que a torna familiar para quem já teve contato com Java ou C++.

---

## 1. Variáveis e Constantes

Atualmente, as boas práticas recomendam evitar o uso de `var` em favor de:

- `let`: Para valores que podem ser reatribuídos durante a execução.
- `const`: Para valores que devem permanecer fixos (constantes).

```javascript
let idade = 25;
const nome = "XPTO";

idade = 26; // Permitido
// nome = "Outro"; // Erro! Constantes não podem ser alteradas.
```

---

## 2. Tipos de Dados

O JavaScript possui tipagem dinâmica, ou seja, o tipo da variável é definido automaticamente pelo valor atribuído.

- **String:** `"Texto"` ou `'Texto'`
- **Number:** `10`, `5.5`
- **Boolean:** `true` ou `false`
- **Array:** `[1, 2, 3]`
- **Object:** `{ nome: "XPTO", versao: 1.0 }`

---

## 3. Operadores Matemáticos

Os operadores seguem a lógica aritmética padrão:

| Operador | Descrição |
| :---: | :--- |
| `+` | Soma |
| `-` | Subtração |
| `*` | Multiplicação |
| `/` | Divisão |
| `%` | Resto da divisão (Módulo) |

---

## 4. Estruturas Condicionais (`if/else`)

Utilizadas para controle de fluxo e tomada de decisão.

```javascript
let hora = 14;

if (hora < 12) {
    console.log("Bom dia!");
} else if (hora < 18) {
    console.log("Boa tarde!");
} else {
    console.log("Boa noite!");
}
```

---

## 5. Funções

Blocos de código reutilizáveis que executam tarefas específicas.

```javascript
// Declaração clássica
function saudar(usuario) {
    return "Olá, " + usuario + "!";
}

// Arrow Function (Sintaxe moderna)
const somar = (a, b) => a + b;

console.log(saudar("XPTO")); // Saída: Olá, XPTO!
```

---

## 6. Estruturas de Repetição (Loops)

Utilizados para repetir uma ação enquanto uma condição for verdadeira.

```javascript
// Loop de 0 a 4
for (let i = 0; i < 5; i++) {
    console.log("Iteração número: " + i);
}
```

---

## 7. Comentários

Utilize comentários para documentar a lógica do seu código:

- `//` : Comentário de uma única linha.
- `/* ... */` : Bloco de comentário para múltiplas linhas.

> **Nota Importante:** O JavaScript é case-sensitive. Isso significa que `VariavelXPTO` e `variavelxpto` são tratadas como entidades diferentes.