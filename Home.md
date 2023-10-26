# A sintaxe básica do Markdown

Acima está um título de nível 1 (criado utilizando um #)

## Parágrafos 

A palavra Parágrafo é um título de nível 2 (criado utilizando ##)

Os parágrafos são criados com pelo menos uma linha em branco.

## Listas


### Listas não ordenadas.

Podem ser criadas utilizando *, +, -

* item 1
* item 2

Pode-se misturar símbolos diferentes na mesma lista, mas o mais comum é usar símbolos diferentes para níveis diferentes.

* item 1
  + subitem 1.1
* item 2
  + subitem 2.1
  + subitem 2.2
    - subsubitem 2.2.1

### Listas Ordenadas

1. Cebolas
2. Batatas
3. Ovos
   1. Cozidos
   2. Crus

## Formatação

* _itálico_, escrevendo o texto entre dois _.
* **negrito**, utilizando dois ** no inicio e dois ** no fim.
* ~~rasurado~~, é obtido com dois ~~ no inicio e dois ~~ no fim.
* ´´fonte monoespaçada´´, é obtido com dois ´´ no incio e dois ´´ no fim.

## Fonte Monoespaçada

> To be or not to be
>
> --William Shakespear

Referenciar algo é feito usando > ao inicio da linha.

## Codigo

Caso queiram escrever uma secção de código na mesma linha `print ("Hello World!")`

Se for necessário uma listagem de código, deve-se usar 3 ´.


```python
if __name__ == '__main__':
    print("Hello World!")
```

    a=0
    x = 0

## Links

* [UAlg](https://ualg.pt)
* [Github] (https://github.com)
* Um link para o ficheiro [README](../blob/main/README.md) no mesmo repositório.
* Link para outra página do mesmo wiki: **TODO**

#### Links de referencia

O link para a [Universidade do algarve][ualg], ou para o [Github][1], ou para [google]

[ualg]: https://www.ualg.pt
[google]: https://google.com
[1]: https://github.com

## Imagens

