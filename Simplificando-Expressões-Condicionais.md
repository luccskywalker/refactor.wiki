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


**Solução**: Decompose the complicated parts of the conditional into separate methods: the condition, then and else. Decomponha as partes complicadas da condicional em métodos separados: a condição, então e senão (`else`).
```
if (isSummer(date)) {
  charge = summerCharge(quantity);
}
else {
  charge = winterCharge(quantity);
}
```