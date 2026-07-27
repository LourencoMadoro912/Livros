# colecoes em java

List → lista ordenada, aceita duplicados.
   
  ->Implementações: ArrayList, LinkedList.

  ->Uso: quando importa a ordem de inserção.

<--------------------------------------------------->

      List<String> nomes = new ArrayList<>();
      nomes.add("Ana");
      nomes.add("Carlos");
      nomes.add("Ana"); // permitido

<--------------------------------------------------->




Set → conjunto sem duplicados.

  ->Implementações: HashSet, TreeSet.

  ->Uso: quando não pode haver repetição.

<--------------------------------------------------->
      Set<String> bairros = new HashSet<>();
      bairros.add("Esturro");
      bairros.add("Macurungo");
      bairros.add("Esturro"); // ignorado
<--------------------------------------------------->


Map → pares chave-valor.

  ->Implementações: HashMap, TreeMap.

  ->Uso: quando precisa associar uma chave única a um valor.

<------------------------------------------------------>

      Map<Integer, String> alunos = new HashMap<>();
      alunos.put(101, "Carlos");
      alunos.put(102, "Ana");
      System.out.println(alunos.get(101)); // Carlos

<------------------------------------------------------>


Queue → fila (FIFO).

  ->Implementações: LinkedList, PriorityQueue.

  ->Uso: quando precisa processar elementos na ordem de chegada.

<------------------------------------------------------->

Queue<String> fila = new LinkedList<>();
fila.add("Carlos");
fila.add("Ana");
System.out.println(fila.poll()); // Carlos

<------------------------------------------------------->






