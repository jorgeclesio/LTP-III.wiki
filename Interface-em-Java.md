Em Java, há uma outra forma para se tirar proveito de todos os benefícios do polimorfismo sem ter que acoplar tanto as suas classes com vários níveis de herança. Você pode estabelecer um fator em comum entre as classes, criando uma espécie de contrato.

Para esse contrato, não importa a forma como será implementado, a única coisa que importa é que seus métodos (cláusulas) sejam implementados de alguma forma. Isso lembra algo? Sim, é bastante parecido com um método abstrato cujo corpo você só define na superclasse para que todas as subclasses herdem a obrigação de implementá-lo.

Esse tipo de contrato Java é conhecido como `Interface`.

Uma interface se parece bastante com uma classe abstrata que tenha apenas métodos abstratos, mas no lugar de declará-la como uma classe, utilizamos a palavra reservada `interface`:

> `public interface Produto{`
>  `public abstract double getValor();`
> `}`

Como todo método sem corpo de uma interface é abstrato, o uso do modificador abstract é opcional. Não precisamos também adicionar o modificador public, pois seus métodos também são públicos por padrão. Podemos simplificar a escrita da interface Produto deixando apenas:

> ```public interface Produto{```
>  ```double getValor();```
> ```}```

**Fonte: **Desbravando java e Orientação a Bojetos - Rodrigo Turini
