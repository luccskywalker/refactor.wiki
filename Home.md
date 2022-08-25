# Projeto voltado para o aprendizado de conteúdos relacionados a refatoração

## O que é Refatoração?

* É um conjunto de técnicas reunidas para reescrever o código fonte, buscando agilidade e legibilidade do mesmo, facilitando a adição de novas features. Pode-se dizer que a Refatoração é um conjunto de pequenos ajustes, que facilitam a manutenção do código, como localizar a origem de um erro, otimizando o tempo gasto em sua correção. 

* É uma mudança no código que não altera o comportamento observável do sistema. 

***

## Por quê Refatorar?
* O intuito de utilizarmos a refatoração consiste na melhora do entendimento do código para outros desenvolvedores. Assim, caso seja necessário realizar alguma manutenção do código, outro desenvolvedor conseguirá ler o código com mais clareza, otimizando o tempo gasto na resolução do problema. 


***


## Quando Refatorar?
Quando seu código estiver com cheirinho.

*Exemplos:
* * Repetição de Código
* * Funções Extremamente Longas
* * (Quando alterações em classes e funções implicam em modificações em outros lugares)
* * Excesso  de Comentários
* * Código não utilizado.
* * Quantidade grande de Parâmetros das Funções

Quanto mais tempo se leva para refatorar, pior fica a execução de uma eventual manutenção.
> Metáfora da cozinha: se sua cozinha estiver suja e bagunçada, mesmo sendo possível cozinhar, chegará um ponto que será inviável, necessitando organizar os alimentos e a louça antes de cozinhar novamente. O mesmo acontece com o código, se ele ficar bagunçado, a tendência é que ele piore , acumulando complexidade, resultando em uma situação que nem mesmo o próprio desenvolvedor saberá onde inserir uma função nova ou corrigir algum bug que por ventura possa aparecer.
***


## Como Refatorar?
Categorias das receitas de refatoração, com base nos cheiros. 
***

Para que a refatoração ocorra são necessários:
- Planejar alterações atômicas, ou seja, cada refatoração é um ajuste sobre algo específico, fazendo uma mudança de menor escopo. Isso pode ser bastante útil caso um ajuste não funcione corretamente, tendo de ser descartado, enquanto os demais ajustes continuam sendo reaproveitáveis.
- O código deve estar (e continuar) limpo, seguindo práticas de [Clean Code](https://github.com/Brisanet/typescript/blob/main/docs/Style%20Guide.md), onde o código naturalmente é de fácil compreensão e sem funções repetidas ou desnecessárias.
- Não deve haver desenvolvimento de novas features. É interessante separar estes processos, visto que cada um tem uma finalidade diferente. Novas features adicionam ou alteram funções e comportamentos do sistema, enquanto a refatoração é focada na legibilidade e manutenção do código-fonte.
- Toda refatoração deve passar nos testes.


## Técnicas de Refatoração
[Métodos de Codificação](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o): A maior parte das refatorações são dedicadas à codificação mais apropriadas de métodos . Em sua maioria, métodos excessivamente longos são a raiz do problema. Os caprichos nesses métodos mascaram a lógica de execução, tornando-os muito difíceis de entender para aplicar mudanças no código-fonte.
- [Método de Extração](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#m%C3%A9todo-de-extra%C3%A7%C3%A3o)
- [Método de Internalização](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#m%C3%A9todo-de-internaliza%C3%A7%C3%A3o)
- [Extrair Variável](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#extrair-vari%C3%A1vel)
- [Variável Temporária em Linha](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#vari%C3%A1vel-tempor%C3%A1ria-em-linha)
- [Substituir Variável Temporária por Consulta](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#substituir-vari%C3%A1vel-tempor%C3%A1ria-por-consulta)
- [Dividir Variável Temporária](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#dividir-vari%C3%A1vel-tempor%C3%A1ria)
- [Remover Atribuições a Parâmetros](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#remover-atribui%C3%A7%C3%B5es-a-par%C3%A2metros)
- [Substituir Método por Objeto de Método](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#substituir-m%C3%A9todo-por-objeto-de-m%C3%A9todo)
- [Algoritmo Substituto](https://github.com/luccskywalker/refactor/wiki/M%C3%A9todos-de-Codifica%C3%A7%C3%A3o#algoritmo-substituto)

