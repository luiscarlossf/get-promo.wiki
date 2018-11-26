## Objetivo
O projeto get-promo tem o objetivo de desenvolver um sistema capaz de disseminar notícias e propaganda baseado na geolozalização e perfil do cliente. Terão dois tipos de usuários do sistema, o anunciante e o receptor dos anúncios. Ambos precisam se cadastrar antes no sistema para poder usufruir dos seus serviços. 

## Tecnologias
Para o desenvolvimento da aplicação será utilizado o Ionic, um SDK de software livre completo para desenvolvimento de aplicativos móveis híbridos criado por Max Lynch, Ben Sperry e Adam Bradley da Drifty Co. em 2013. Em relação a persistência de dados, o SQLite é um banco de dados leve, simples e muito usado no mundo backend. Podendo ser usado junto ao Ionic, decidimos usar essa ferramenta no banco de dados. 

O servidor da aplicação será construído com o Node.js.  O Node.js foi planejado e criado para lidar especificamente com aplicações do tipo no qual estamos desenvolvendo, em rede. E mais, ele foi projetado para lidar com alta concorrência em tempo real. Com isso, ele é capaz de lidar com milhares de clientes conectados ao mesmo tempo, consumindo pouca memória e exigindo pouco processamento do servidor. 

Como IDE, usaremos o Visual Studio Code. O que na verdade é um editor que vem com suporte para a sintaxe do ES6, bem como suporte a TypeScript. O Visual Studio Code é gratuito e funciona em macOS, Windows e Linux.

## Arquitetura do Sistema
O Projeto Get Promo é dividido em dois sistemas: a aplicação em si com o cliente e outro sistema no servidor. Como já vimos, a arquitetura central do sistema por completo é Cliente- Servidor. No entanto, o sistema na parte do cliente usa a arquitetura MVC e o sistema do servidor da aplicação usa a arquitetura Black Board.

## Diagrama de Classes
[Link para visualizar diagrama](https://drive.google.com/file/d/12fXs28aTeER_46iax-j1yXabOOqVbPpM/view?usp=sharing)

## Referências
[Documentação Ionic](https://ionicframework.com/docs/)

[Documentação TypeScript](https://www.typescriptlang.org/docs/handbook/basic-types.html)

[Documentação Angular](https://angular.io/docs)


