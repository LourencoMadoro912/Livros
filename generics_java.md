#Generics em java



O que são Generics?
    -Generics permitem parametrizar tipos.

    -Em vez de trabalhar com Object e fazer casts, 
     você define o tipo que a classe, interface ou
     método vai manipular.

    -Isso traz segurança de tipos (evita erros em 
     tempo de execução) e reutilização (mesmo código
     funciona para diferentes tipos).

Sem Generics:
<------------------------------------------------------->
    List lista = new ArrayList();
    lista.add("Java");
    String nome = (String) lista.get(0); // precisa de cast

<------------------------------------------------------->


Com Generics:
<------------------------------------------------------->
     List<String> lista = new ArrayList<>();
     lista.add("Java");
     String nome = lista.get(0); // sem cast, mais seguro
<------------------------------------------------------->


Principais Usos:

-> Classes Genéricas: 
<------------------------------------------------------------------------>
class Caixa<T> {
    private T conteudo;
    public void setConteudo(T conteudo) { this.conteudo = conteudo; }
    public T getConteudo() { return conteudo; }
}

Caixa<String> caixa = new Caixa<>();
caixa.setConteudo("Livro");
System.out.println(caixa.getConteudo()); // Livro

<------------------------------------------------------------------------>


->Métodos Genéricos:
<------------------------------------>
public <T> void imprimir(T valor) {
    System.out.println(valor);
}
imprimir(10);      // Integer
imprimir("Java");  // String

<------------------------------------>

->Interfaces Genéricas:
<------------------------------------------------------------------------->
interface Repositorio<T> {
    void salvar(T entidade);
}

class UsuarioRepo implements Repositorio<Usuario> {
    public void salvar(Usuario u) { System.out.println("Salvando " + u); }
}
<------------------------------------------------------------------------->


->Wildcards (?):
Unbounded wildcard → List<?> aceita qualquer tipo.



->Vantagens

: Segurança de tipos → evita ClassCastException.

: Reutilização → código genérico funciona para vários tipos.

