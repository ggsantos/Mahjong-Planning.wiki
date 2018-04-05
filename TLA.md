A *Temporal Logic of Actions* (TLA), produzido por Leslie Lamport: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html), introduz o conceito de tempo para fórmulas lógicas. Para que isto seja possível, são introduzidos operadores para representar "sempre", "em algum momento" e "em seguida". Tais operadores são:

* □ : Sempre
* ◇ : Em algum momento
* ○ : Em seguida

Com a utilização da TLA é possível transformar afirmações como "Para qualquer estado, se um requerimento de um recurso acontece, então ele irá, em algum momento, ser atendido" na fórmula: □(*request* -> ◇*acknowledged*), onde *request* representa o ato de requerer um recurso e *akwonledged* representa o ato de atender.

Como é possível especificar a ação de um estado em um momento do tempo, a TLA proporciona uma maneira relativamente simples para formalizar o fluxo do jogo. Por este motivo, é desejado utilizar a TLA para a formalização do programa que irá simular o fluxo de jogo e permitir a interação das IAs e do jogador.

Será utilizada a [TLA Toolbox](https://lamport.azurewebsites.net/tla/toolbox.html) para a escrita e verificação da formalização em TLA.