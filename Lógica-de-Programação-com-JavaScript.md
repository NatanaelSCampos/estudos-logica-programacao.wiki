# Introdução à Lógica de Programação com JavaScript

A lógica de programação é a base para qualquer desenvolvedor. Ela envolve uma série de passos e decisões que definem como um problema será resolvido. Vamos explorar alguns dos conceitos mais básicos usando a linguagem JavaScript.

---

## O que é Lógica de Programação?

Lógica de programação refere-se à sequência de instruções que definem a execução de uma tarefa ou a resolução de um problema. Compreender a lógica é fundamental para desenvolver algoritmos eficazes, que são a base dos programas de computador.

### Principais Conceitos de Lógica de Programação:

1. **Sequência**: A ordem em que as instruções são executadas.
2. **Decisão (Condicional)**: Executar instruções com base em condições.
3. **Repetição (Loop)**: Repetir instruções até que uma condição seja atendida.
4. **Entrada/Saída**: Receber dados do usuário ou de outras fontes e exibir resultados.

---

## Sintaxe Básica do JavaScript

JavaScript é uma linguagem muito usada para web e possui uma sintaxe simples e intuitiva. Aqui estão alguns exemplos básicos que envolvem lógica de programação.

### Variáveis

As variáveis armazenam dados que podem ser usados posteriormente no programa.

```javascript
let nome = "João";
let idade = 25;
```

### Operadores

Operadores são usados para realizar operações em variáveis e valores.

```javascript
let soma = 10 + 5; // Operador de adição
let subtracao = 10 - 5; // Operador de subtração
let multiplicacao = 10 * 5; // Operador de multiplicação
let divisao = 10 / 5; // Operador de divisão
```

### Estruturas Condicionais

Usamos as estruturas condicionais para tomar decisões no código, baseadas em condições verdadeiras ou falsas.

#### Exemplo de Condicional `if`

```javascript
let idade = 18;

if (idade >= 18) {
    console.log("Você é maior de idade.");
} else {
    console.log("Você é menor de idade.");
}
```

#### Exemplo de Condicional `switch`

```javascript
let cor = "vermelho";

switch (cor) {
    case "vermelho":
        console.log("A cor é vermelho.");
        break;
    case "azul":
        console.log("A cor é azul.");
        break;
    default:
        console.log("Cor não reconhecida.");
}
```

### Laços de Repetição (Loops)

Os loops são usados para repetir um bloco de código várias vezes.

#### Exemplo de Loop `for`

```javascript
for (let i = 0; i < 5; i++) {
    console.log("Repetição número: " + i);
}
```

#### Exemplo de Loop `while`

```javascript
let i = 0;

while (i < 5) {
    console.log("Repetição número: " + i);
    i++;
}
```

---

## Funções

As funções permitem que você reutilize blocos de código ao longo do seu programa.

#### Exemplo de Função Simples

```javascript
function saudacao(nome) {
    return "Olá, " + nome + "!";
}

console.log(saudacao("Maria")); // Chamada da função
```

#### Função com Condicional

```javascript
function verificarIdade(idade) {
    if (idade >= 18) {
        return "Maior de idade";
    } else {
        return "Menor de idade";
    }
}

console.log(verificarIdade(20)); // Maior de idade
```

---

## Conclusão

A lógica de programação é a base do desenvolvimento de software. Usar JavaScript para aprender esses conceitos é uma ótima maneira de se familiarizar com o raciocínio que está por trás de cada programa. Continuar praticando e aplicando esses conceitos é essencial para se tornar um desenvolvedor habilidoso.

---

> **Próximos passos:** Pratique criando mais exemplos e aplicando as estruturas de controle, loops e funções em problemas do dia a dia.
