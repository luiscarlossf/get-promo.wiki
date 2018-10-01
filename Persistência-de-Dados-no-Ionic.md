O Ionic Storage disponibiliza um jeito prático de você realizar a persistência de dados de suas aplicações, o Ionic Storage. O Storage é um maneira fácil de armazenar pares de chave/valor e objetos JSON. Storage usa uma variedade de mecanismos de armazenamento na sua estrutura interna, escolhendo a melhor dependendo do ambiente da aplicação. Quando rodada em um contexto de aplicação nativa, o Storage prioriza o uso do SQLite, já na Web ou aplicações Web Progressivas, ele usa IndexedDB, WebSQL(depreciada) e localstorage, nessa ordem. 


## PRELIMINARES

Tenha certeza de que todo o ambiente de desenvolvimento foi configurado corretamente antes de continuar. Você pode ver o [Tutorial Ionic](https://github.com/luiscarlossf/get-promo/wiki/Tutorial-IONIC), que ensina como realizar essa tarefa de configuração de ambiente.

Como o objetivo do tutorial é mostrar implementação da persistência de dados no Ionic, para não fugir do assunto, vamos usar como exemplo uma aplicação Ionic pronta, disponível no link abaixo:

* [Aplicação Todo para Linux](https://mega.nz/#!TDAngYRL)
* Chave de Decodificação: `!QYQtjcLRLpMQmjgqrWk5TZ_5zmIEOEHGVyUkdNAfk5c`


* [Aplicação Todo para Windows](https://mega.nz/#!7W4EGSqJ)
* Chave de Decodificação: `!H8DumjMloFBg2lsRlro9CRjTAmY_xvvyufE-rvb78zQ`


> 1. Descompacte o arquivo **todo.zip**
> 2. Abra o terminal no local onde o arquivo foi descompactado.
> 2. Execute o comando abaixo para testar o aplicativo

   `$ ionic serve`

Lembrando que os conceitos apresentados nesse tutorial, poderão ser usados em qualquer outra aplicação.

## PERSISTINDO OS DADOS COM O STORAGE
A **aplicação todo** permite ao usuários:

* Visualizar a lista de todo's
* Adicionar novos todo's
* Visualizar os detalhes do todo

A **aplicação todo** está funcionando normalmente, só que os dados criados não estão sendo armazenado em algum lugar. Ou seja, assim que você recarregar a aplicação, você perderá todos os seus dados (o que não é ideal).

O que vamos fazer agora é criar um serviço chamado **Data** que manipulará o armazenamento e recuperação de dados para nós. Usaremos o serviço **Ionic Storage** fornecido para nos ajudar a fazer isso. 

### Criando e Definindo Data provider

> Execute o seguinte comando para gerar um serviço **Data**:

`$ ionic g provider Data`

> Modifique o arquivo **./src/providers/data/data.ts** para refletir o seguinte:

``` js
import { Storage } from '@ionic/storage';
import { Injectable } from '@angular/core';
 
@Injectable()
export class Data {
 
  constructor(public storage: Storage){
 
  }
 
  getData() {
    return this.storage.get('todos'); 
  }
 
  save(data){
    this.storage.set('todos', data);
  }
 
}
```

Crie a classe **Data**, declarando ela como um **@Injectable**. No nosso construtor, insira a referência ao serviço **Storage**. 

Nossa função **save** simplesmente pega todos os itens do array e salva isso no banco, sempre que os itens sofrer alguma mudança chamaremos essa função. 

### Configurando Storage

Precisamos também configurar o serviço **Storage** (isso requer um novo import no **@NgModule** localizado em **./src/app/**), assim como o **Data provider** no nosso arquivo **app.module.ts**.

> Modifique o arquivo **src/app/app.module.ts** para refletir o seguinte:

``` js
import { BrowserModule } from '@angular/platform-browser';
import { NgModule, ErrorHandler } from '@angular/core';
import { IonicApp, IonicModule, IonicErrorHandler } from 'ionic-angular';
import { IonicStorageModule } from '@ionic/storage';
import { MyApp } from './app.component';
import { HomePage } from '../pages/home/home';
import { AddItemPage } from '../pages/add-item/add-item';
import { ItemDetailPage } from '../pages/item-detail/item-detail';
import { Data } from '../providers/data';
 
@NgModule({
  declarations: [
    MyApp,
    HomePage,
    AddItemPage,
    ItemDetailPage
  ],
  imports: [
    BrowserModule,
    IonicModule.forRoot(MyApp),
    IonicStorageModule.forRoot()
  ],
  bootstrap: [IonicApp],
  entryComponents: [
    MyApp,
    HomePage,
    AddItemPage,
    ItemDetailPage
  ],
  providers: [Data, {provide: ErrorHandler, useClass: IonicErrorHandler}]
})
export class AppModule {}
```

Note que temos esses serviços declarados no array de **providers**, sem incluir nada nos arrays **declarations** ou **entryComponents**.

### Aplicando o serviço Data
Agora precisamos atualizar o **home.ts** para fazer uso desse novo serviço.

> Modifique o arquivo **src/pages/home/home.ts** para refletir o seguinte:

``` js
import { Component } from '@angular/core';
import { ModalController, NavController } from 'ionic-angular';
import { AddItemPage } from '../add-item/add-item'
import { ItemDetailPage } from '../item-detail/item-detail';
import { Data } from '../../providers/data';
 
@Component({
  selector: 'page-home',
  templateUrl: 'home.html'
})
export class HomePage {
 
  public items = [];
 
  constructor(public navCtrl: NavController, public modalCtrl: ModalController, public dataService: Data) {
 
    this.dataService.getData().then((todos) => {
 
      if(todos){
        this.items = todos;
      }
 
    });
 
  }
 
  ionViewDidLoad(){
 
  }
 
  addItem(){
 
    let addModal = this.modalCtrl.create(AddItemPage);
 
    addModal.onDidDismiss((item) => {
 
          if(item){
            this.saveItem(item);
          }
 
    });
 
    addModal.present();
 
  }
 
  saveItem(item){
    this.items.push(item);
    this.dataService.save(this.items);
  }
 
  viewItem(item){
    this.navCtrl.push(ItemDetailPage, {
      item: item
    });
  }
 
}
```
Pronto, aqui é o fim do nosso código. Novamente, estamos importando o serviço **Data** e passando ele para nosso construtor. Estamos ainda configurando o **items** para ser vazio no início, e recuperando os dados usando o serviço **Data**. Se alguns itens forem retornados, ele insere esses items na lista, caso contrário o array fica vazio novamente. 

É importante notar aqui que o **getData** retorna um **promise** não o dado em si. A recuperação dos dados do armazenamento é assícrona, o que significa que nossa aplicação continuará rodando enquanto os dados são carregados. Um **promise** nos permite fornecer alguma ação sempre que o carregamento dos dados for finalizado, sem ter que pausar a aplicação inteira. 

Finalmente, também adicionamos a função **save** no serviço **Data** quando um novo **item** é adicionado. Dessa forma, agora essa função atualizará nosso array de **items** com os novos dados mantidos, mas também salvará uma cópia no serviço **Data** pra que esses dados estejam disponíveis na próxima vez que a aplicação for carregada. 

A documentação completa do Ionic está disponível em https://ionicframework.com/docs/ .

## Uso do Storage de modo geral
> Primeiro, se você gostaria de usar SQLite, instale o cordova-sqlite-storage plugin:

`$ ionic cordova plugin add cordova-sqlite-storage`

> Em seguida, instale o pacote (vem como padrão nas versões Ionic > V1):

`$ npm install --save @ionic/storage`

> Depois disso, adicione na lista de imports na sua declaração **NgModules** (por exemplo, na **src/app/app.module.ts**):

``` js
import { IonicStorageModule } from '@ionic/storage';


@NgModule({
  declarations: [
    // ...
  ],
  imports: [
    BrowserModule,
    IonicModule.forRoot(MyApp),
    IonicStorageModule.forRoot()
  ],
  bootstrap: [IonicApp],
  entryComponents: [
    // ...
  ],
  providers: [
    // ...
  ]
})
export class AppModule {}
```

> Finalmente, injete em algum dos seus componentes ou páginas: 

``` js
import { Storage } from '@ionic/storage';

export class MyApp {
  constructor(private storage: Storage) { }

  ...

  // set a key/value
  storage.set('name', 'Max');

  // Or to get a key/value pair
  storage.get('age').then((val) => {
    console.log('Your age is', val);
  });
}
```

### Configurando Storage

O mecanismo de armazenamento pode ser configurado com prioridades específicas do mecanismo de armazenamento ou com opções de configuração personalizadas para passar para o localForage. Veja a documentação de configuração do localForage para opções possíveis: https://github.com/localForage/localForage#configuration

Observação: As configurações personalizadas serão unidas com a configuração padrão.

``` js
import { IonicStorageModule } from '@ionic/storage';

@NgModule({
  declarations: [...],
  imports: [
    IonicStorageModule.forRoot({
      name: '__mydb',
      driverOrder: ['indexeddb', 'sqlite', 'websql']
    })
  ],
  bootstrap: [...],
  entryComponents: [...],
   providers: [...]
})
export class AppModule { }
```









