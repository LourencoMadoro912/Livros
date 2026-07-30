#lambdas em stream, java 

Lambdas nos Streams:

-Streams precisam de funções para manipular dados.
-Essas funções são passadas como expressões lambda.
-Assim você evita criar classes anônimas e escreve direto a lógica.

*Exemplos Clássicos

1. Filtrar elementos
<------------------------------------------------------------------->
List<String> nomes = List.of("Ana", "Carlos", "Beatriz");

nomes.stream()
     .filter(n -> n.startsWith("C"))   // lambda: condição
     .forEach(System.out::println);
👉 Aqui n -> n.startsWith("C") é uma lambda que retorna true/false.
<------------------------------------------------------------------->



2. Transformar elementos (map)
<------------------------------------------------------------------------------------->
List<String> nomes = List.of("Ana", "Carlos");

List<String> maiusculos = nomes.stream()
                               .map(n -> n.toUpperCase()) // lambda: transformação
                               .collect(Collectors.toList());

System.out.println(maiusculos); // [ANA, CARLOS]
<------------------------------------------------------------------------------------->




3. Reduzir valores
<------------------------------------------------------------------------------------->
List<Integer> numeros = List.of(1, 2, 3, 4, 5);

int soma = numeros.stream()
                  .reduce(0, (a, b) -> a + b); // lambda: soma acumulada

System.out.println(soma); // 15
<------------------------------------------------------------------------------------->




4. Ordenar com Comparator
<------------------------------------------------------------------------------------->
List<String> nomes = new ArrayList<>(List.of("Carlos", "Ana", "Beatriz"));

nomes.stream()
     .sorted((a, b) -> a.compareTo(b)) // lambda: comparação
     .forEach(System.out::println);
<------------------------------------------------------------------------------------>


Resumindo
filter → usa lambda para decidir quem entra.

map → usa lambda para transformar cada elemento.

reduce → usa lambda para acumular valores.

sorted → usa lambda para comparar elementos.
