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

**Problema**: Muitos métodos executam ações similares que são diferentes apenas em seus valores internos, números ou operações.

```
fivePercentRaise()
tenPercentRaise()
```

**Solução**: Combine esses métodos usando um parâmetro que passará o valor necessário. 

```
raise(percentage)
```

## Substitua Parâmetros por Métodos Explícitos

**Problema**: Um método está dividido em partes, cada qual funcionando sobre o valor de um parâmetro.

```
 setValue(name: string, value: number): void {
  if (name.equals("height")) {
    height = value;
    return;
  }
  if (name.equals("width")) {
    width = value;
    return;
  }
  
}
```

**Solução**: Extraia as partes individuais do método em seus próprios métodos, então chame-os ao invés de chamar o método original. 

```
setHeight(arg: number): void {
  height = arg;
}
setWidth(arg: number): number {
  width = arg;
}
```

## Preservar um Objeto Inteiro

**Problema**: Você pega vários valores de um mesmo objeto e passa-os como parâmetros para outro método.

```
let low = daysTempRange.getLow();
let high = daysTempRange.getHigh();
let withinPlan = plan.withinRange(low, high);
```

**Solução**: Ao invés disso, tente passar o objeto inteiro. 

```
let withinPlan = plan.withinRange(daysTempRange);
```