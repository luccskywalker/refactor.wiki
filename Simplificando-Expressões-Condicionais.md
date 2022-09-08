As lógica na construção de algumas condicionais tendem a ficarem cada vez mais complicadas com o decorrer do tempo, por isso existem algumas técnicas de refatoração para combater isto.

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


## Substituir Condicionais Aninhadas por Cláusulas Separadas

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

## Substituir Condicionais por Polimorfismo

**Problema**: Você tem uma condicional que executa várias ações dependendo do tipo ou das propriedades do objeto.
```
class Bird {
  // ...
  getSpeed(): number {
    switch (type) {
      case EUROPEAN:
        return getBaseSpeed();
      case AFRICAN:
        return getBaseSpeed() - getLoadFactor() * numberOfCoconuts;
      case NORWEGIAN_BLUE:
        return (isNailed) ? 0 : getBaseSpeed(voltage);
    }
    throw new Error("Should be unreachable");
  }
}
```

**Solução**: Crie subclasses correspondentes correspondentes às partes da condicional. Nelas, crie um método compartilhado e o mova o código de cada parte correspondente da condicional para ele. Em seguida, substitua a condicional pela chamada do método relevante. O resultado é que a implementação adequada será via polimorfismo dependendo da classe do objeto.
```
abstract class Bird {
  // ...
  abstract getSpeed(): number;
}

class European extends Bird {
  getSpeed(): number {
    return getBaseSpeed();
  }
}
class African extends Bird {
  getSpeed(): number {
    return getBaseSpeed() - getLoadFactor() * numberOfCoconuts;
  }
}
class NorwegianBlue extends Bird {
  getSpeed(): number {
    return (isNailed) ? 0 : getBaseSpeed(voltage);
  }
}

// Somewhere in client code
let speed = bird.getSpeed();
```

## Introduzir Objetos Nulos

**Problema**: Desde que alguns métodos retornem `null` ao invés de objetos reais, você tem muitas verificações para `null` em seu código.
```
if (customer == null) {
  plan = BillingPlan.basic();
}
else {
  plan = customer.getPlan();
}
```

**Solução**: Ao invés de `null`, retorne um objeto nulo que exiba o comportamento padrão.
```
class NullCustomer extends Customer {
  isNull(): boolean {
    return true;
  }
  getPlan(): Plan {
    return new NullPlan();
  }
  // Some other NULL functionality.
}

// Replace null values with Null-object.
let customer = (order.customer != null) ?
  order.customer : new NullCustomer();

// Use Null-object as if it's normal subclass.
plan = customer.getPlan();
```

## Inserir Declaração

**Problema**: Para que certas partes do código funcionem corretamente, certas condições ou valores precisam ser verdadeiros.
```
getExpenseLimit(): number {
  // Should have either expense limit or
  // a primary project.
  return (expenseLimit != NULL_EXPENSE) ?
    expenseLimit:
    primaryProject.getMemberExpenseLimit();
}
```

**Solução**: Substitua as suposições por declarações mais específicas de verificação.
```
getExpenseLimit(): number {
  // TypeScript and JS doesn't have built-in assertions, so we'll use
  // good-old console.error(). You can always extract this into a
  // designated assertion function.
  if (!(expenseLimit != NULL_EXPENSE ||
       (typeof primaryProject !== 'undefined' && primaryProject))) {
      console.error("Assertion failed: getExpenseLimit()");
  }

  return (expenseLimit != NULL_EXPENSE) ?
    expenseLimit:
    primaryProject.getMemberExpenseLimit();
}
```