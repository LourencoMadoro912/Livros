#Stream em java

-Conceito Básico:
     Um Stream não é uma estrutura
     de dados, mas sim um pipeline 
     de operações sobre elementos.

-Fonte: 
       ->coleções
       ->arrays
       ->arquivos

*Operações são lazy (executadas apenas 
 quando um terminal é chamado).
*Um stream só pode ser consumido uma vez.

-Tipos de Operações:

1. Intermediárias (retornam outro Stream)

    *filter → seleciona elementos.

    *map → transforma elementos.

    *sorted → ordena.

    *distinct → remove duplicados.

    *flatMap → achata coleções aninhadas.

2. Terminais (produzem resultado)

    *forEach → executa ação em cada elemento.

    *collect → transforma em lista, set, map.

    *count → conta elementos.

    *reduce → agrega valores (ex.: soma).

    *findFirst → retorna primeiro elemento.

-Exemplos Práticos:

Filtrar e imprimir
<---------------------------------------------------------------------->
List<String> nomes = Arrays.asList("Ana", "Carlos", "Beatriz");
nomes.stream()
     .filter(n -> n.startsWith("C"))
     .forEach(System.out::println); // Carlos
<---------------------------------------------------------------------->


Mapear e coletar
<---------------------------------------------------------------------->
List<Integer> numeros = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> quadrados = numeros.stream()
                                 .map(n -> n * n)
                                 .collect(Collectors.toList());
System.out.println(quadrados); // [1, 4, 9, 16, 25]
<---------------------------------------------------------------------->



Redução
<------------------------------------------------->
int soma = numeros.stream()
                  .reduce(0, (a, b) -> a + b);
System.out.println(soma); // 15
<------------------------------------------------->
