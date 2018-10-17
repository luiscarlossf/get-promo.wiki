## Fluxo de desenvolvimento de código

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2016.2-Time05-SalasFGA/img/politicadebranches.png)

Seguindo o modelo apresentado de baixo para cima: cada desenvolvedor deve ter sua branch caso seja alocado para trabalhar em um caso de uso. Terminado o trabalho, o mesmo deve submeter a branch ao sistema de integracão contínua. Caso todos os testes tenham resultado positivo, o desenvolvedor solicita a revisão da branch para um outro desenvolvedor. Estando em perfeito estado, a branch deve ser acoplada à branch principal do caso de uso. As branches de caso de uso devem ser integradas à branch _dev_, após apresentar resultados posivitos na integracão contínua. Por sua vez a branch _dev_ somente será integrada a _master_ na entrega das releases.

Original: https://github.com/fga-eps-mds/2016.2-SAS_FGA/wiki/Plano-de-Ger%C3%AAncia-de-Configura%C3%A7%C3%A3o-de-Software#3132-pol%C3%ADtica-de-monitoramento-de-c%C3%B3digo