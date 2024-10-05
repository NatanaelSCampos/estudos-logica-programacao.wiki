<h1>Introdução</h1>

<p>
A introdução à lógica de programação é o ponto de partida para qualquer pessoa que queira aprender a programar. Ela aborda conceitos básicos, como variáveis, operadores, estruturas de controle (como condicionais e loops) e funções. Esta fase é crucial para construir uma base sólida antes de avançar para tópicos mais complexos, e JavaScript é uma ótima linguagem para isso.
</p>

<p>Exemplo de código básico em JavaScript:</p>

<pre><code>
let nome = "João";
let idade = 25;

if (idade >= 18) {
    console.log(nome + " é maior de idade.");
} else {
    console.log(nome + " é menor de idade.");
}
</code></pre>

<hr />

<h1>Sobre Estrutura de Dados</h1>

<p>
A estrutura de dados é uma área da ciência da computação que estuda como organizar e armazenar dados de forma eficiente. Ela fornece diferentes maneiras de representar e manipular informações, dependendo das necessidades específicas de um programa. Exemplos de estruturas de dados incluem arrays, listas ligadas, pilhas, filas, árvores, entre outras.
</p>

<p>Exemplo de um array simples em JavaScript:</p>

<pre><code>
let numeros = [1, 2, 3, 4, 5];
console.log(numeros[0]); // Imprime 1
</code></pre>

<hr />

<h1>Notação O</h1>

<p>
A notação O (Big O notation) é uma forma de descrever a complexidade de tempo de um algoritmo em termos do crescimento de sua entrada. Ela permite aos programadores entender como o tempo de execução de um algoritmo aumenta à medida que o tamanho dos dados de entrada aumenta. A notação O é usada para comparar algoritmos e determinar sua eficiência em termos de tempo de execução.
</p>

<hr />

<h1>Algoritmos de Ordenação</h1>

<p>
Os algoritmos de ordenação são métodos utilizados para reorganizar uma coleção de itens em uma determinada ordem. Existem vários tipos de algoritmos de ordenação, cada um com suas próprias características e eficiência. Alguns exemplos incluem o MergeSort, QuickSort, BubbleSort e SelectionSort.
</p>

<hr />

<h1>Recursividade</h1>

<p>
A recursividade é um conceito em programação onde uma função é capaz de chamar a si mesma durante sua execução. Ela é frequentemente usada para resolver problemas que podem ser divididos em casos menores e similares ao problema original. A recursividade é uma técnica poderosa, mas requer cuidado para evitar loops infinitos e garantir que haja uma condição de parada.
</p>

<p>Exemplo de recursividade em JavaScript:</p>

<pre><code>
function fatorial(n) {
    if (n === 0) {
        return 1;
    } else {
        return n * fatorial(n - 1);
    }
}

console.log(fatorial(5)); // Imprime 120
</code></pre>

<hr />

<h1>MergeSort</h1>

<p>
O MergeSort é um algoritmo de ordenação baseado na divisão e conquista. Ele divide a lista de elementos em sublistas menores, ordena cada sublista e, em seguida, combina as sublistas ordenadas para obter a lista final ordenada. O MergeSort é conhecido por sua eficiência e estabilidade, tornando-o uma escolha popular para ordenação de grandes conjuntos de dados.
</p>

<p>Exemplo de MergeSort em JavaScript:</p>

<pre><code>
function mergeSort(arr) {
    if (arr.length <= 1) {
        return arr;
    }

    const meio = Math.floor(arr.length / 2);
    const esquerda = arr.slice(0, meio);
    const direita = arr.slice(meio);

    return merge(mergeSort(esquerda), mergeSort(direita));
}

function merge(esquerda, direita) {
    let resultado = [];
    let i = 0;
    let j = 0;

    while (i < esquerda.length && j < direita.length) {
        if (esquerda[i] < direita[j]) {
            resultado.push(esquerda[i]);
            i++;
        } else {
            resultado.push(direita[j]);
            j++;
        }
    }

    return resultado.concat(esquerda.slice(i)).concat(direita.slice(j));
}

console.log(mergeSort([5, 3, 8, 4, 2])); // Imprime [2, 3, 4, 5, 8]
</code></pre>

<hr />

<h1>QuickSort</h1>

<p>
O QuickSort é outro algoritmo de ordenação baseado na divisão e conquista. Ele seleciona um elemento como pivô, reorganiza os elementos em torno do pivô de forma que os menores fiquem à esquerda e os maiores à direita. Em seguida, ele aplica recursivamente essa operação nas sublistas resultantes. O QuickSort é rápido e eficiente, especialmente para conjuntos de dados grandes.
</p>

<p>Exemplo de QuickSort em JavaScript:</p>

<pre><code>
function quickSort(arr) {
    if (arr.length <= 1) {
        return arr;
    }

    const pivô = arr[arr.length - 1];
    const esquerda = [];
    const direita = [];

    for (let i = 0; i < arr.length - 1; i++) {
        if (arr[i] < pivô) {
            esquerda.push(arr[i]);
        } else {
            direita.push(arr[i]);
        }
    }

    return [...quickSort(esquerda), pivô, ...quickSort(direita)];
}

console.log(quickSort([5, 3, 8, 4, 2])); // Imprime [2, 3, 4, 5, 8]
</code></pre>

<hr />

<h1>SelectionSort</h1>

<p>
O SelectionSort é um algoritmo de ordenação simples e intuitivo. Ele percorre a lista de elementos e, a cada iteração, seleciona o menor elemento e o move para a posição correta. Esse processo é repetido até que todos os elementos estejam ordenados. Embora seja fácil de implementar, o SelectionSort não é tão eficiente quanto outros algoritmos de ordenação, especialmente para grandes conjuntos de dados.
</p>

<p>Exemplo de SelectionSort em JavaScript:</p>

<pre><code>
function selectionSort(arr) {
    for (let i = 0; i < arr.length; i++) {
        let menor = i;

        for (let j = i + 1; j < arr.length; j++) {
            if (arr[j] < arr[menor]) {
                menor = j;
            }
        }

        if (menor !== i) {
            [arr[i], arr[menor]] = [arr[menor], arr[i]];
        }
    }

    return arr;
}

console.log(selectionSort([5, 3, 8, 4, 2])); // Imprime [2, 3, 4, 5, 8]
</code></pre>
