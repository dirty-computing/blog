---
layout: post
title: "Qual o maior e menor valor fornecido pelo usuário?"
author: "Jefferson Quesado"
tags: java fp stream programação-competitiva
base-assets: "/assets/max-min-entrada-user/"
pixmecoffe: jeffquesado
twitter: jeffquesado
---

> Baseado na minha resposta sobre
> [Maior e menor valor](https://pt.stackoverflow.com/a/286018/64969).

Aqui temos um problema clássico de warmup de programação competitiva (mesmo não
sendo aqui o escopo de programação competitiva). Precisamos usar Java e
descobrir, de acordo com a entrada do usuário, qual o maior e o menor valor
fornecido por ele.

Ah, sim, o final da entrada é dado pelo número `0`. Enquanto não for `0`, tá
valendo! Nesse caso aqui vou considerar que a entrada é dada lendo um número
por linha, mas pode não ser o caso. Estou indo pelo tradicional de programação
competitiva. Vou assumir aqui que toda entrada contém pelo menos um número
antes do final da entrada.

# Lendo valores

Java clássico é chato para começar a ler valores. E, sinceramente, não quero me
delongar muito nessa questão não, nem entrar em muitos detalhes. Você precisa
primeiro decidir de onde vai ler. Normalmente, para questões de programação
competitiva, lemos a partir da entrada padrão, dado pelo Java como `System.in`.

Porém, o tipo de
[`System.in`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#in)
é
[`InputStream`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html).
E o tipo `InputStream` não oferece muitas facilidades de leitura, ele funciona
fornecendo bytes. Para facilitar a interação, normalmente usamos um
[`Scanner`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html),
que esse sim, por sua vez, permite pedir para ele um inteiro, ou um `double`,
ou alguns outros tipos a partir do input.

Assim, eu posso simplesmente usar o `Scanner` e, a partir dele, obter os
`double`s que eu preciso para manusear. Por exemplo:

```java
try (final var sc = new Scanner(System.in)) {
    final var d = sc.nextDouble();
    System.out.println(d);
}
```

Sim, `Scanner` aloca um recurso então você precisa liberar, por isso vale a
pena colocar ele em um `try-with-resources`.

Ok, mas aqui estamos falando de Java e programação competitiva. Vale sempre
colocar esse tipo de operação debaixo de um buffer. Para isso, podemos usar um
`BufferedInputStream`:

```java
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {

    final var d = sc.nextDouble();
    System.out.println(d);
}
```

O `BufferedInputStream` vai guardar valores da lida do `stdin` para leituras
posteriores, enquanto que o `Scanner` simplesmente avança o `InputStream`
debaixo dele até achar o próximo token adequado.

Como é uma questão bem controlada, não vou me ater a casos de borda, como o
usuário fechar a `stdin` antes de fornecer o número que para a leitura. Isso
é o suficiente para fazer a leitura completa.

# Resposta simples: lendo e reagindo

A primeira solução para esse problema é simplesmente ler e reagir. Para isso,
preciso dar um jeito de identificar a primeira leitura, afinal essa é uma
leitura especial: ela que vai determinar o meu primeiro máximo e mínimo.

Existem algumas maneiras de fazer isso:

- isolando a primeira leitura
- flag externa indicando se houve a primeira leitura
- usando o sistema de tipos do Java para indicar se houve a primeira leitura

## Isolando a primeira leitura

Aqui, vamos primeiro ler um número garantido, para depois seguir na leitura e
atualizar o estado interno. Inicialmente, leio um número, e então uso essa
leitura para determinar quem é o `max` e o `min` até o momento. Após essa
leitura, as leituras posteriores vão determinar qual estado vou atualiar, se
houver necessidade de atualizar.

Eu imagino o laço de leitura (para este caso específico) como um loop infinito
incondicional, e uma quebra do laço no momento da leitura. Então minha
estrutura geral de pensamento é assim:

```python
max, min = leitura()
while true:
    valorLido = leitura()
    if valorLido == 0:
        break;
    if valorLido > max:
        max = valorLido
    elif valorLido < min:
        min = valorLido
```

Em termos mais, digamos, Java, seria assim:

```java
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {
    double max, min;
    double valorLido = sc.nextDouble();

    max = min = valorLido;
    while(true) {
        valorLido = sc.nextDouble();
        if (valorLido == 0.0) {
            break;
        }
        if (valorLido > max) {
            max = valorLido;
        } else if (valorLido < min) {
            min = valorLido;
        }
    }

    System.out.println("Maior valor: " + max);
    System.out.println("Menor valor: " + min);
}
```

Envelope isso na `main`, não esqueça de declarar que ele pode lançar exceções
do tipo `IOException` e pode empacotar a resposta, isso é o suficiente.

## Flag com booleano

Podemos, no lugar de usar uma leitura fora do laço, indicar através de um
booleano que aquela é a primeira leitura. Basicamente vai ser um branching logo
após a leitura? Vai. Mas funciona bem.

```java
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {

    boolean primeiraLeitura = true;
    double max, min;
    max = min = Double.NaN;

    while(true) {
        final var valorLido = sc.nextDouble();
        if (primeiraLeitura) {
            max = min = valorLido;
            primeiraLeitura = false;
        } else {
            if (valorLido == 0.0) {
                break;
            }
            if (valorLido > max) {
                max = valorLido;
            } else if (valorLido < min) {
                min = valorLido;
            }
        }
    }

    System.out.println("Maior valor: " + max);
    System.out.println("Menor valor: " + min);
}
```

## Flag com o sistema de tipos

Bem, Java não fornece naturalmente union types arbitrários. Mas, felizmente,
para os tipos primitivos ele fornece uma espécie de union type daquele tipo com
`null`: os wrappers! No caso, podemos usar o `Double` como esse union type! E
assim usar o valor fora dos `double` mas dentro do tipo da variável para
indicar que não houve leitura desse dado:

```java
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {

    Double max, min;

    while(true) {
        final var valorLido = sc.nextDouble();
        if (max == null) {
            max = min = valorLido;
        } else {
            if (valorLido == 0.0) {
                break;
            }
            if (valorLido > max) {
                max = valorLido;
            } else if (valorLido < min) {
                min = valorLido;
            }
        }
    }

    System.out.println("Maior valor: " + max);
    System.out.println("Menor valor: " + min);
}
```

# Aglutinando toda a resposta

Uma alternativa para esse problema seria uma leitura exaustiva em um
`ArrayList` para, só então, determinar o maior e o menor. Posso isolar esse
comportamento em uma pequena função:

```java
ArrayList<Double> lerTudo(Scanner sc) {
    final var allDoubles = new ArrayList<Double>();
    double d;
    while ((d = sc.nextDouble()) != 0.0) {
        allDoubles.add(d);
    }
    return allDoubles;
}
```

Após obter a lista, podemos usar métodos bem semelhantes aos anteriores para
obter o maior e o menor. Por exemplo:

```java
final ArrayList<Double> lista;
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {
    
    lista = lerTudo(sc);
}
// assumindo que sempre tem algum elemento
double max, min;
max = min = lista.getFirst();
for (final var valorLido: lista) {
    // não tem problema ler duplicado o primeiro elemento, não altera o resultado
    if (valorLido > max) {
        max = valorLido;
    } else if (valorLido < min) {
        min = valorLido;
    }
}
System.out.println("Maior valor: " + max);
System.out.println("Menor valor: " + min);
```

Mas eu também posso iterar a lista múltiplas vezes e obter o maior e o menor
valor da lista a partir de uma stream de double! O começo é idêntico, então vou
nesse momento ignorar o bootstrapping de leitura e focar só no uso da lista:

```java
final ArrayList<Double> lista;
// ... magia pra preencher lista
final var max = lista.stream()
        .mapToDouble(Double::doubleValue)
        .max()
        .getAsDouble();
final var min = lista.stream()
        .mapToDouble(Double::doubleValue)
        .min()
        .getAsDouble();
System.out.println("Maior valor: " + max);
System.out.println("Menor valor: " + min);
```

Isso resolve o problema, mas tem duas iterações completas na lista. Não é o
ótimo que eu gostaria mas resolve. Mas também tem outra alternativa! Podemos
usar um outro objeto que guarda outros valores, mas que carrega consigo o
máximo e o mínimo das leituras da streaming! Que é o `DoubleSummaryStatistics`!

```java
final ArrayList<Double> lista;
// ... magia pra preencher lista
final var summary = lista.stream()
        .mapToDouble(Double::doubleValue)
        .summaryStatistics();

final var max = summary.getMax();
final var min = summary.getMin();
System.out.println("Maior valor: " + max);
System.out.println("Menor valor: " + min);
```

Se eu quiser simplesmente obter a mesma coisa sem precisar transformar em um
`DoubleStream` eu posso usar o
[`Collector` já conhecido por esse fim](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Collectors.html#summarizingDouble(java.util.function.ToDoubleFunction)),
que produz exatamente um `DoubleSummaryStatistics`:

```java
final ArrayList<Double> lista;
// ... magia pra preencher lista
final var summary = lista.stream()
        .collect(Collectors.summarizingDouble(Double::doubleValue));

final var max = summary.getMax();
final var min = summary.getMin();
System.out.println("Maior valor: " + max);
System.out.println("Menor valor: " + min);
```

## Collector ou gatherer?

Ok, temos aqui uma questão que precisamos lidar com "eventos" e dar uma
resposta para ele. Será que é um caso de usarmos um gatherer no lugar de um
collector? Vamos ver no próprio Computaria o que temos de informação sobre
isso...

Em
[Criando um Collector novo para o Java]({% post_url 2026/2026-09-08-java-collector-criando-necessario %})
começamos desenhando um coletor, afinal queríamos apenas uma informação do
final do processamento: quais eram os elementos "inéditos" para uma determinada
chave. Porém é possível ver que, naquele caso em específico, era possível
ganhar valor expondo o valor inédito no momento em que ele era encontrado.

Agora, qual o caso que queremos aqui? Apenas obter o maior e o menor valor. Não
temos aqui acréscimo de valor ao detectar algo. Não é algo como "detecte os
picos locais das funções", é apenas o máximo e o mínimo global de uma função.
Para esse tipo de problema, não estaríamos abstraindo uma operação
intermediária, então o gatherer não resolve o problema.

Para mais leiturar sobre gatherers aqui no Computaria, temos também o post
sobre a entrada de gatherers na linguagem java!
[Java 24 chegou! Vamos reescrever streams com gatherers!]({% post_url 2025/2025-03-21-java-24-gatherers %})

## Um collector próprio

O `DoubleSummaryStatistics` faz muita coisa além de apenas armazenar o máximo e
o mínimo. Que tal escrever um collector próprio para ele? Vamos exercitar a
mesma coisa que foi exercitada no artigo já citado
[Criando um Collector novo para o Java]({% post_url 2026/2026-09-08-java-collector-criando-necessario %}),
mas também vou beber da escrita de collectors que aprendi muito exercitando a
criação de todo o framework de streams no Java 7, que posteriormente documentei
aqui
[Reinventando a roda: como escrever streams sem usar stream como base]({% post_url 2026/2026-05-06-reinventando-roda-java-streams %}).

Recapitulando o que temos sobre collectors:

- precisamos de um estado inicial
- uma função para receber um novo evento (precisa acumular internamente)
- uma função para combinar dois estados (pode retornar novo objeto)
- um finalizador

Para esse caso específico, não precisamos de um `finisher`, podemos retornar o
próprio objeto que usamos para fazer a coleção.

Para o estado inicial, precisamos indicar que não houve leitura alguma. Afinal,
só posso comparar algo para obter maior ou menor a partir de dois elementos, um
só não dá.

E finalmente temos a combinação: se um deles estiver no estado inicial, devo
pegar exclusivamente o valor do outro. Agora, se ambos estiverem já com alguma
leitura, preciso pegar o menor dos `min` e o maior dos `max`.

Vamos começar pelo nosso objeto em questão, ele precisa de 3 estados:

- primeira leitura, pra marcar estado inicial
- máximo
- mínimo

Então, nossa classe é isso aqui:

```java
public class MaxMinState {
    private boolean primeiraLeitura = true;
    private double max;
    private double min;

    public double max() {
        return max;
    }

    public double min() {
        return min;
    }

    public boolean primeiraLeitura() {
        return primeiraLeitura;
    }
}
```

A combinação dele é bem básica. Vamos com ela?

```java
public static MaxMinState merge(MaxMinState lhs, MaxMinState rhs) {
    if (lhs.primeiraLeitura) {
        return rhs;
    }
    if (rhs.primeiraLeitura) {
        return lhs;
    }

    // aqui eu já garanto que, se um dos estados não teve leitura, eu retorno o
    // outro estado

    // resolve o máximo e mínimo dos dois estados
    final var max = Math.max(lhs.max, rhs.max);
    final var min = Math.min(lhs.min, rhs.min);

    return new MaxMinState(max, min);
}
```

E pra isso vou colocar um construtor privado simplesmente para indicar esse
tipo de criação, de um estado em que não partimos do zero:

```java
private MaxMinState(double max, double min) {
    this.primeiraLeitura = false; // já tive uma leitura prévia
    this.max = max;
    this.min = min;
}
```

Finalmente, para acumular um elemento:

```java
public void acc(double e) {
    if (primeiraLeitura) {
        this.max = this.min = e;
        this.primeiraLeitura = false;
        return;
    }
    if (e > this.max) {
        this.max = e;
    } else if (e < this.min) {
        this.min = e;
    }
}
```

E agora eu posso usar isso em um collector! A classe inteira fica assim:

```java
public class MaxMinState {
    private boolean primeiraLeitura;
    private double max;
    private double min;

    public double max() {
        return max;
    }

    public double min() {
        return min;
    }

    public boolean primeiraLeitura() {
        return primeiraLeitura;
    }

    // preciso do construtor padrão por conta do construtor com max/min
    // e com isso posso absorver o `primeiraLeitura = true` para apenas o
    // escopo necessário
    public MaxMinState() {
        this.primeiraLeitura = true;
    }

    private MaxMinState() {
        this.primeiraLeitura = false; // já tive uma leitura prévia
        this.max = max;
        this.min = min;
    }

    public void acc(double e) {
        if (primeiraLeitura) {
            this.max = this.min = e;
            this.primeiraLeitura = false;
            return;
        }
        if (e > this.max) {
            this.max = e;
        } else if (e < this.min) {
            this.min = e;
        }
    }

    public static MaxMinState merge(MaxMinState lhs, MaxMinState rhs) {
        if (lhs.primeiraLeitura) {
            return rhs;
        }
        if (rhs.primeiraLeitura) {
            return lhs;
        }

        // aqui eu já garanto que, se um dos estados não teve leitura, eu retorno o
        // outro estado

        // resolve o máximo e mínimo dos dois estados
        final var max = Math.max(lhs.max, rhs.max);
        final var min = Math.min(lhs.min, rhs.min);

        return new MaxMinState(max, min);
    }

    public static Collector<Double, ?, MaxMinState> collector() {
        return Collector.of(
            MaxMinState::new,
            MaxMinState::acc,
            MaxMinState::merge
        );
    }
}
```

E o uso disso seria assim:

```java
final ArrayList<Double> lista;
// ... magia pra preencher lista
final var mms = lista.stream()
        .collect(MaxMinState.collector());

final var max = mms.max();
final var min = mms.min();
System.out.println("Maior valor: " + max);
System.out.println("Menor valor: " + min);
```

# Transformando leitura em evento

Ok, fizemos uma resposta que aglutina toda a resposta em uma lista só e depois
processamos a lista. Agora, conseguimos fazer melhor ainda? Por exemplo,
poderíamos transformar a leitura em uma função que emite doubles até encontrar
um valor específico?

Bem, sim. Inclusive eu tenho uma pergunta sobre isso:
[Como transformar uma leitura de números diretamente em stream?](https://pt.stackoverflow.com/q/286810/64969)
E tem essa
[resposta do Victor Stafusa](https://pt.stackoverflow.com/a/287352/64969).
Inclusive o contexto em que criei essa pergunta foi justamente para ter uma
maneira mais expressiva para comentar sobre a captura do mínimo e máximo sem
precisar armazenar tudo em uma grande lista!

Basicamente, podemos transformar a leitura de um `double` em um
`DoubleSupplier`. Afinal, a interface `Scanner` não lança exceções ao fazer a
leitura do token:

```java
try (final var bis = new BufferedInputStream(System.in);
        final var sc = new Scanner(bis)) {

    final var mms = Stream.generate(sc::nextDouble)
        .takeWhile(z -> z != 0)
        .collect(MaxMinState.collector());

    final var max = mms.max();
    final var min = mms.min();
    System.out.println("Maior valor: " + max);
    System.out.println("Menor valor: " + min);
}
```

Aqui, estou gerando a `stream` continuamente, gerando novos elementos chamando
o `sc::nextDouble`. O caso em que eu leio o número 0 é a minha condição de
parada, daí o `takeWhile(z -> z != 0)`.

A vantagem dessa abordagem é que não preciso me preocupar com a quantidade de
memória ocupada: ela sempre será `O(1)`. E também permite o pensamento o mais
localizado possível, pois agora eu só preciso reagir a um evento, e toda a
evolução da resposta é orientada a cada coisinha por vez que chega até o meu
colletor.
