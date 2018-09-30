O Ionic Storage disponibiliza um jeito prático de você realizar a persistência de dados de suas aplicações, o Ionic Storage. O Storage é um jeito fácil de armazenar pares de chave/valor e objetos JSON. Storage usa uma variedade de engenharias de armazenamento na sua estrutura interna, escolhendo a melhor dependendo do ambiente da aplicação. Quando rodada em um contexto de aplicação nativa, o Storage prioriza o uso do SQLite, já na web ou aplicações Web Progressivas, ele uso IndexedDB, WebSQL(depreciada) e localstorage, nessa ordem. 

## Antes de começar
Tenha certeza de que todo o ambiente de desenvolvimento foi configurado corretamente antes de continuar. Você pode ver o [Tutorial Ionic](https://github.com/luiscarlossf/get-promo/wiki/Tutorial-IONIC), que ensina como realizar essa tarefa de configuração de ambiente.

Como o objetivo do tutorial é mostrar implementação da persistência de dados no Ionic, para não fugir do assunto, vamos usar como exemplo uma aplicação Ionic pronta, disponível no link abaixo:

* [Aplicação Todo](https://www.facebook.com)

Lembrando que os conceitos apresentados nesse tutorial, pode ser usado em qualquer outra aplicação.

