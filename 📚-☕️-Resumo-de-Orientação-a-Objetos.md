Welcome to the certified-programmer-java wiki!

**ORIENTAÇÃO A OBJETOS**

_Um paradigma de programação baseado em objetos onde os programadores podem abstrair (ignorar características menos importantes) um objeto da vida real para virtual, implementando um conjunto de classes que definem os objetos representantes no sistema de software._

**CLASSE**

_Um projeto de modelagem de um objeto, se importando somente com os aspectos relevantes em um determinado contexto (abstração), contendo atributos (comportamentos) e métodos (características)._

**OBJETO**

_É uma instância (concretização de um molde) de uma classe._

_Para criar (instanciar) um objeto, basta usar a palavra chave new:_

```java
Funcionario funcionario = new Funcionario();
```
**HERANÇA**

_É o mecanismo pelo qual o código definido na superclasse possa ser reutilizado na subclasse, aproveitando os atributos e métodos._

_Exemplo: Subclasse Gerente herdando a superclasse Funcionário, **reescrita (sobrescrevendo, override)**._

```java
class Funcionario {
   protected double salario;
   double getBonificacao() {
      return this.salario * 0.20;
   }	
}

class Gerente extends Funcionario {
   double getBonificacao() {
      return this.salario * 0.50;
   }
}
```
**ENCAPSULAMENTO**

_Encapsular no sentido de esconder, modificando o acesso dos membros da classe. Consiste na separação de aspectos internos e externos de um objeto, permitindo assim o acesso aos atributos de maneira controlada e impedindo o acesso direto ao atributo._
_Um padrão amplamente usado é criar Getteres e Setters._ 

_Só é permitido usar um único modificador de acesso por vez, são quatro modificadores de acesso, ou modificadores de visibilidade:_

_Default (nenhum modificador), Public, Private e Protected._

**1. DEFAULT:**
Visível e acessada por classes que estão no **mesmo pacote**.

**2. PUBLIC:**
Visível e acessada por classes de **todos os pacotes**.

**3. PRIVATE :**
Visível e acessada somente pela **própria classe**.

**4. PROTECTED:**
Visível e acessada por classes que estão no **mesmo pacote**, igual ao DEFAULT, com a diferença que pode ser **também** acessado (**através de herança**) por uma subclasse **de qualquer outro pacote**.

**POLIMORFISMO**

_É a capacidade de um objeto poder ser referenciado de várias formas. Exemplo:_

```java
public static void main(String[] args) {
   // TODO Auto-generated method stub
   Funcionario funcionario = new Gerente();
   funcionario.salario = 1000.00;
   System.out.println(funcionario.getBonificacao());	
}
```

_A decisão sobre qual método deve ser chamado sempre vai ser decidida em tempo de execução,  referenciando ao método do Gerente, saída: 500.0._

**CLASSES ABSTRATAS**

_É uma classe que não pode ser instanciada, para que somente seja acessada através de herança e para tirar proveito do polimorfismo._
_Exemplo: Em um determinado sistema não existe uma Pessoa no diagrama de classes e/ou de banco e como regras de negócios é inadmissível criar o objeto Pessoa sem que ela seja um Cliente ou Funcionário, usamos a palavra chave abstract._

```java
abstract class Pessoa {
   String nome;
   String cpf;
   //...
}
```

**MÉTODOS ABSTRATOS** - _É um método de uma classe abstrata sem implementação (somente a assinatura), obrigando a reescrita (override) que seja implementado na classe herdada._
_Exemplo: Qualquer classe que estender a classe Pessoa será obrigada a torná-lo "concreto" o método abstrato getIdentificacao()._
_**Repare que os métodos abstract terminam com ponto e vírgula, em vez de chaves.**_

```java
abstract class Pessoa {
   String nome;
   String cpf;
   abstract String getIdentificacao();
}
```

**INTERFACES**

_É uma espécie de superclasse 100% abstrata. É uma forma de garantir uma comunicação em que uma classe possua um determinado método no momento que implementá-la. Uma interface pode ser vista como "contratos", que são as assinaturas de métodos (métodos abstratos) e/ou os valores constantes, podendo ser "assinados", ou seja, implementados dentro de uma classe._

```java
interface Autenticavel {
   boolean autentica(int senha);
}
	
class Gerente extends Funcionario implements Autenticavel {
   private int senha;
   public boolean autentica(int senha) {
      if(this.senha != senha) {
         return false;
      }
         return true;
   }
}
```

**SOBRECARGA** - Métodos com o mesmo nome desde de que tenham parâmetros diferentes. (**Overloading**, não confundir com **overriding**).

**MODIFICADORES NÃO REFERENTE A ACESSO**

_Os modificadores: **synchronized, native e strictfp**, não cai na prova._

**<MODIFICADOR> final class** - _Significa que a classe não pode ser **subclassificada (herdada)**._

**<MODIFICADOR> final <TIPO_RETORNO> <NOME_METODO>()** - _Significa que o método não pode ser **sobrescrito (override)**._

**<MODIFICADOR> final <TIPO> <NOME_ATRIBUTO>** - _Só pode ter seu valor atribuído uma única vez, seja na própria declaração ou no construtor, tornando assim, uma constante._

```java
public class MinhaClasse {
   final int x = 1;
   final int y;
   public MinhaClasse(int y) {
      this.y = y;
   }
}
```

**<MODIFICADOR> static class** - _Classes static são classes declaradas dentro de outra classe que podem ser usadas sem a necessidade de uma instância._

```java
public class MinhaClasse {
   public static class ClasseInterna { }
}

//Então podemos acessar assim:
MinhaClasse.ClasseInterna instancia = new MinhaClasse.ClasseInterna();
```

**<MODIFICADOR> static <TIPO_RETORNO> <NOME_METODO>()** - _Os métodos static podem ser chamados sem uma instância. São ótimos como utilitários._

**<MODIFICADOR> static <TIPO> <NOME_ATRIBUTO>** - _Os atributos static possuem o mesmo valor para todas as instâncias de um objeto (dentro de uma mesma JVM, dentro de um mesmo ClassLoader)._

```java
public class MinhaClasse { 
   static int valorGlobal = 1; 
   public static int getValorGlobal() { 
      return valorGlobal; 
   } 
}

//Então, podemos fazer o seguinte:
MinhaClasse c1 = new MinhaClasse(); 
MinhaClasse c2 = new MinhaClasse(); 
MinhaClasse.valorGlobal = 2; 
System.out.println(c1); //imprime 2 
System.out.println(c2); //imprime 2
```

**OBSERVAÇÕES E DICAS**

* _Sempre que vir uma questão com lógica complexa, certifique-se de olhar os modificadores de acesso primeiro._

* _Modificadores de acesso para classes, somente Default ou Public._

_Os modificadores não referentes a acesso vem sempre antes da palavra chave class. Exemplo:_

```java
final class Funcionario { }
public final class Funcionario { }
```
	

* _Em Java não é possível que uma classe faça herança de múltiplas classes (Herança múltipla)._

_O motivo disso é que se uma classe herdasse outras duas classes, entretanto essas duas classes herdadas possuem métodos com a mesma assinatura porém com implementações diferentes, a subclasse não saberia qual implementação do método ela deveria usar._

* _Uma classe pode implementar mais de uma interface, separado por vírgula._
```java
class Gerente extends Funcionario implements Interface1, Interface2 { }
```

* _A palavra reservada **extends** pode ser usada para as interfaces, que é quando uma interface herda outra(s) interface(s)._

```java
public interface SubInterface extends Interface1, Interface2 { }
```

* _Não é possível marcar uma classe como abstract e final ao mesmo tempo, pois elas têm significados quase que opostos. Uma classe abstract precisa ser subclassificada, enquanto que uma classe final não deve ser subclassificada._

* **Package** - _É uma unidade de organização de código, assim podemos separar as diversas classes, interfaces e exceções relacionadas que temos em nossos projeto._
_Os diretórios estão diretamente relacionados aos pacotes e costumam agrupar classes de funcionalidades similares ou relacionadas._
_Todas as classes pertencem a um pacote, sendo que, caso o pacote não seja explicitamente declarado, a classe fará parte do default package._
_Vale lembrar que java é case sensitive e Class é o nome de uma classe e_
_não podemos usá-lo para definir uma nova classe._
```java
// no package => package "default"
class Person {
   //...
}
```
_Se a classe Cliente está no pacote contas, ela deverá estar no diretório com o mesmo nome: contas. _
_Se ela se localiza no pacote br.com.company.contas, significa que está no diretório br/com/company/contas._
```java
package br.com.company.contas;
class Cliente {
   // ...
}
```
* **Diferença entre Import e Herança**  

_Herança quando há relação de **É UM**. Exemplo: Gerente **É UM** Funcionário, portanto há uma relação de herança._
```java
class Gerente extends Funcionario {
   // ...
}
```

_import quando há relação de **TEM UM**. Exemplo: Pessoa **TEM UM** Endereço, portanto utilizamos o import._
```java
import Endereco;
public class Pessoa {
   private Endereco endereco;
}
```

* **Import static** - _Importa apenas métodos e atributos estáticos de uma classe, usando a palavra-chave static juntamente com o import._
```java
import static model.Utils.*; // import static
```