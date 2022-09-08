Essas técnicas fazem suas chamadas de métodos mais simples e fáceis de entender. Isto, por sua vez, simplifica as interfaces para interação entre classes.

## Renomear Método

**Problema**: O nome de um método não explica o que ele faz.

`getsnm()`

**Solução**: Renomear o método.

`getSecondName()`


## Adicionar Parâmetro

**Problema**: Um método não possui dados suficientes para executar determinadas ações.

`getContact()`

**Solução**: Criar um novo parâmetro para passar o dado necessário.

`getContact(Date)`


## Remover Parâmetro

**Problema**: Um parâmetro não é utilizado no escopo do método.

`getContact(Date)`

**Solução**: Remover o parâmetro inutilizado.

`getContact()`


## Separar Busca da Modificação

**Problema**: Você tem um método que retorna um valor, mas também muda alguma coisa dentro dele?

`getTotalOutstandingAndSetReadyForSummaries()`

**Solução**: Separe o método em dois métodos separados. Como você deve ter entendido, um deles irá retornar o valor e o outro irá modificar o objeto. 

```
getTotalOutstanding()
setReadyForSummaries()
```

## Parametrize Métodos

**Problema**: Muitos métodos executam ações similares que são diferentes apenas seus valores internos, números ou operações.

```
fivePercentRaise()
tenPercentRaise()
```

**Solução**: Combine esses métodos usando um aprâmetro que passará o valor necessário. 

```
rRaise(percentage)
```