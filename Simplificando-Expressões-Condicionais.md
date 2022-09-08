Condicionais tendem a ficarem cada vez mais complicadas em suas lógicas com o decorrer do tempo, e ainda existem mais técnicas para combater isto também.

## Decomposição de Condicional

**Problema**: Você tem uma condicional complexa (`if-then/else` ou `switch`).
```
if (date.before(SUMMER_START) || date.after(SUMMER_END)) {
  charge = quantity * winterRate + winterServiceCharge;
}
else {
  charge = quantity * summerRate;
}
```


**Solução**: Decomponha as partes complicadas da condicional em métodos separados: a condição, então e senão (`else`).
```
if (isSummer(date)) {
  charge = summerCharge(quantity);
}
else {
  charge = winterCharge(quantity);
}
```

## Consolidar Expressões Condicionais

**Problema**: Você tem múltiplas condicionais que levam ao mesmo resultado ou ação.
```
disabilityAmount(): number {
  if (seniority < 2) {
    return 0;
  }
  if (monthsDisabled > 12) {
    return 0;
  }
  if (isPartTime) {
    return 0;
  }
  // Compute the disability amount.
  // ...
}
```


**Solução**: Consolide todas estas condicionais em uma única expressão.
```
disabilityAmount(): number {
  if (isNotEligibleForDisability()) {
    return 0;
  }
  // Compute the disability amount.
  // ...
}
```

## Consolidar Fragmentos Duplicados na Condicional

**Problema**: Código idêntico pode ser encontrado em todas as partes de uma condicional.
```
if (isSpecialDeal()) {
  total = price * 0.95;
  send();
}
else {
  total = price * 0.98;
  send();
}
```


**Solução**: Mova estes fragmentos repetitivos para fora do escopo da condicional.
```
if (isSpecialDeal()) {
  total = price * 0.95;
}
else {
  total = price * 0.98;
}
send();
```

## Remover 'Flags' de Controle

**Problema**: Você tem uma variável do tipo boolean que age como uma 'flag' ou chave de controle para múltiplas expressões 'booleanas'.

**Solução**: Ao invés da variável, use `break`, `continue` e `return`.


## Substituir Condicionais Aninhadas por Cláusulas Individuais

**Problema**: Você tem um grupo de condicionais aninhadas que faz com que seja difícil entender o fluxo de execução do código.
```
getPayAmount(): number {
  let result: number;
  if (isDead){
    result = deadAmount();
  }
  else {
    if (isSeparated){
      result = separatedAmount();
    }
    else {
      if (isRetired){
        result = retiredAmount();
      }
      else{
        result = normalPayAmount();
      }
    }
  }
  return result;
}
```

**Solução**: Isole todas as verificações especiais e casos extremos em cláusulas separadas e coloque-as antes das verificações principais.
```
getPayAmount(): number {
  if (isDead){
    return deadAmount();
  }
  if (isSeparated){
    return separatedAmount();
  }
  if (isRetired){
    return retiredAmount();
  }
  return normalPayAmount();
}
```
