## Antes de começar
Tenha certeza de que todo o ambiente de desenvolvimento foi configurado corretamente antes de continuar. Você pode ver o [Tutorial Ionic](https://github.com/luiscarlossf/get-promo/wiki/Tutorial-IONIC), que ensina como realizar essa tarefa de configuração de ambiente.

Como o objetivo do tutorial é mostrar implementação da persistência de dados no Ionic, para não fugir do assunto, vamos usar como exemplo uma aplicação Ionic pronta, disponível no link abaixo:

* [Aplicação Todo](https://www.facebook.com)

Lembrando que os conceitos apresentados nesse tutorial, pode ser usado em qualquer outra aplicação.

### Storage
Storage is an easy way to store key/value pairs and JSON objects. Storage uses a variety of storage engines underneath, picking the best one available depending on the platform.

When running in a native app context, Storage will prioritize using SQLite, as it's one of the most stable and widely used file-based databases, and avoids some of the pitfalls of things like localstorage and IndexedDB, such as the OS deciding to clear out such data in low disk-space situations.

When running in the web or as a Progressive Web App, Storage will attempt to use IndexedDB, WebSQL, and localstorage, in that order.