Para realizar a especificação formal do programa será utilizada *Temporal Logic of Actions* (TLA). Será utilizada a linguagem de especificação TLA+ (produzido por Leslie Lamport: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)) para escrever as fórmulas da TLA.

A TLA introduz o conceito de tempo para fórmulas lógicas. Para que isto seja possível, são introduzidos operadores para representar "sempre", "em algum momento" e "em seguida". Tais operadores são:

* □ : Sempre
* ◇ : Em algum momento
* ○  : Em seguida

Com a utilização da TLA é possível transformar afirmações como "Para qualquer estado, se um requerimento de um recurso acontece, então ele irá, em algum momento, ser atendido" na fórmula: □(*request* -> ◇*acknowledged*), onde *request* representa o ato de requerer um recurso e *akwonledged* representa o ato de atender.

A TLA permite que o fluxo de jogo seja formalizado de uma maneira relativamente simples, já que é possível especificar a ação que cada estado realiza no tempo. Por este motivo, é desejado utilizar a TLA para a formalização do programa que irá simular o fluxo de jogo e permitir a interação das IAs e do jogador.

Será utilizada a [TLA ToolBox](https://lamport.azurewebsites.net/tla/toolbox.html) para a escrita e verificação da formalização em TLA.