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

## Consolidando Expressões Condicionais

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