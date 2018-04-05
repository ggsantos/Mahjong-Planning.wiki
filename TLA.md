Para realizar a especificação formal do programa será utilizada *Temporal Logic of Actions* (TLA). Será utilizada a linguagem de especificação TLA+ (produzido por Leslie Lamport: [https://lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)) para escrever as fórmulas da TLA.

A TLA introduz o conceito de tempo para fórmulas lógicas. Para que isto seja possível, são introduzidos operadores para representar "sempre", "em algum momento" e "em seguida". Tais operadores são:

* □ : Sempre
* ◇ : Em algum momento
* ○  : Em seguida