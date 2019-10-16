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
