### **Requisitos**

Para usar mapas e gps com ionic, além da instalação do próprio ionic e suas dependências, precisamos criar uma conta na Google API. Esta pode ser feita [aqui](https://console.developers.google.com/apis/dashboard?pli=1). Com a conta feita precisamos das APIs: Google Maps JavaScript API, Google Maps Directions API, Google Maps Distance API, Google Maps Geolocation API.

### **Adicionando APIs e Conseguindo uma Key**

Para adicionar as APIs necessárias, primeiro vá em biblioteca:

![](https://firebasestorage.googleapis.com/v0/b/meu-projeto-incrivel-e8bf7.appspot.com/o/imagem1.png?alt=media&token=24d8466e-46c5-4aa2-b812-490d97bd8391)

Faça a busca da API desejada e ative:

![](https://firebasestorage.googleapis.com/v0/b/meu-projeto-incrivel-e8bf7.appspot.com/o/imagem2.png?alt=media&token=f314514c-2ba4-4fb0-9d34-961643cd9e91)

Agora vamos no nosso projeto, que já deve estar criado, e no nosso index.html, dentro da tag head, declaramos:

`</script>
    <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap"
    async defer></script>`

Isso é um código para usar a API maps da Google, mas ainda precisamos substituir "YOUR_API_KEY" pela chave que vamos conseguir agora. Primeiro vamos voltar para o site de da Google API e escolher a opção credenciais:

![](https://firebasestorage.googleapis.com/v0/b/meu-projeto-incrivel-e8bf7.appspot.com/o/imagem3.png?alt=media&token=d8d65d02-4730-47ac-bf20-cde94b1b7864)

Em seguida, seleione criar credenciais->Chave de API:

![](https://firebasestorage.googleapis.com/v0/b/meu-projeto-incrivel-e8bf7.appspot.com/o/imagem4.png?alt=media&token=1400598a-3afd-465b-a6a6-846a7370a77f)

Agora pegue sua chave e substitua no código.
Antes de começar o desenvolvimento ainda precisamos instalar alguns plugins, use os comandos:

**ionic cordova plugin add cordova-plugin-geolocation --variable GEOLOCATION_USAGE_DESCRIPTION="To locate you"**

**npm install --save @ionic-native/geolocation**

**ionic cordova plugin add cordova-plugin-googlemaps
  --variable API_KEY_FOR_ANDROID="(API_KEY_FOR_ANDROID)"
  --variable API_KEY_FOR_IOS="(API_KEY_FOR_IOS)"**

**npm install --save @ionic-native/core@latest @ionic-native/google-maps@latest**

**ionic cordova plugin add https://github.com/phonegap-plugin-local-notification**

**npm install @ionic-native/phonegap-local-notification**


### **Mapa com Minha Localização**
Agora vamos começar de fato o desenvolvimento. Primeiro vamos no home.html, aqui nós vamos definir um título (mapa), e o id do map (map) que vamos precisar depois:

![](https://firebasestorage.googleapis.com/v0/b/meu-projeto-incrivel-e8bf7.appspot.com/o/imagem5.png?alt=media&token=31a46ea2-7965-475a-aae4-8ae86ed718ae)

Em seguida, no arquivo home.scss, insira o código:

#map{

    width: 100%;

    height: 100%;

}

ele serve para definir o tamanho do mapa, nesse exemplo ele ocupará a tela inteira. Continuando, na pasta app, você encontrará um arquivo app.module.ts, abra-o e faça o import do Geolocation e do Phonegap:

import { Geolocation } from '@ionic-native/geolocation';
import { PhonegapLocalNotification } from '@ionic-native/phonegap-local-notification';

Além disso, no mesmo arquivo, em providers, adicione Geolocation e PhonegapLocalNotification, ficará assim:

  providers: [

    StatusBar,

    SplashScreen,

    Geolocation,
    
    PhonegapLocalNotification

    {provide: ErrorHandler, useClass: IonicErrorHandler}

  ]

Agora copie este código no arquivo home.ts, substituindo o que estiver lá:


import { Component } from '@angular/core';

import { NavController, Platform } from 'ionic-angular';

import { Geolocation } from '@ionic-native/geolocation';

import { PhonegapLocalNotification, LocalNotificationOptions} from '@ionic-native/phonegap-local-notification';

declare var google: any;

@Component({

  selector: 'page-home',

  templateUrl: 'home.html'

})

export class HomePage {

  map: any;

  markers: any;
  
  estabelecimentos = [{

  nome: 'Estabelecimento1',

  lat:-5.083974,

  lng:-42.787884

  },{

  nome: 'Estabelecimento2',

  lat:-5.059952,

  lng:-42.797722

  }]
  
  constructor(public navCtrl: NavController, public geolocation: Geolocation, private platform: Platform, private notification: PhonegapLocalNotification) {}
  
  ionViewWillEnter(){

      this.platform.ready().then(()=>{

          this.initPage();

      })

  }
  
  initPage(){

      this.geolocation.getCurrentPosition().then(result =>{

          this.loadMap(result.coords.latitude, result.coords.longitude);

      })

  }

  loadMap(lat, lng){

      let latLng = new google.maps.LatLng(lat, lng);
      
      let mapOptions = {

        center: latLng,

        zoom: 14,

        mapTypeId: google.maps.MapTypeId.ROADMAP,

        disableDefaultUI: true,

      };
      
      let element = document.getElementById('map');
      
      this.map = new google.maps.Map(element, mapOptions);
      
      let marker = new google.maps.Marker({

        position: latLng,

        title: 'Minha Localizacao',

        icon: 'http://maps.google.com/mapfiles/ms/icons/green-dot.png'

      })
      
       let content = `

      <div id="myid"  class="item item-thumbnail-left item-text-wrap">

        <ion-item>

          <ion-row>

            <h6>`+marker.title+`</h6>

          </ion-row>

        </ion-item>

      </div>
      `   
      this.addInfoWindow(marker, content);

      marker.setMap(this.map);

      this.loadPoints();

      this.checkNotification(lat, lng);

  }
  
      loadPoints() {

        this.markers = [];

        for (const key of Object.keys(this.estabelecimentos)) {

          console.log(this.estabelecimentos[key].nome )

          let latLng = new google.maps.LatLng(this.estabelecimentos[key].lat, this.estabelecimentos[key].lng);

          let marker = new google.maps.Marker({

            position: latLng,

            title: this.estabelecimentos[key].nome

          })

        let content = `

        <div id="myid"  class="item item-thumbnail-left item-text-wrap">

          <ion-item>

            <ion-row>

              <h6>`+this.estabelecimentos[key].nome+`</h6>

            </ion-row>

          </ion-item>

        </div>

        `
        ;

        this.addInfoWindow(marker, content);

        marker.setMap(this.map);

      }

      return this.markers;

    }
  
    addInfoWindow(marker, content) {

        let infoWindow = new google.maps.InfoWindow({

          content: content

        });
  
        google.maps.event.addListener(marker, 'click', () => {

          infoWindow.open(this.map, marker);

        })
        
    }
    
    checkNotification(lat, lng){
    
        for (const key of Object.keys(this.estabelecimentos)) {

          if(parseInt(this.getKm(lat, lng, this.estabelecimentos[key].lat, this.estabelecimentos[key].lng)) <= 1)

          {

              this.addNotification();

          }

        }
    }
    
    rad = function(x){return x*Math.PI/180;} 

    getKm = function(lat1,lon1,lat2,lon2)

    {

        var R = 6378.137; 

        var dLat = this.rad( lat2 - lat1 );

        var dLong = this.rad( lon2 - lon1 );

        var a = Math.sin(dLat/2) * Math.sin(dLat/2) + Math.cos(this.rad(lat1)) * Math.cos(this.rad(lat2)) * Math.sin(dLong/2) * Math.sin(dLong/2);

        var c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));

        var d = R * c;

        return d.toFixed(3); 

    }
    
    async addNotification()

    {

        try{

            const permission = await this.notification.requestPermission();
            
            if(permission === 'granted')

            {
                const options: LocalNotificationOptions = {

                    tag: 'myNotification',

                    body: 'Voce esta proximo de um estabelecimento!'

                }
            
               const myNotification = await this.notification.create('My Notification', options);

               myNotification.close();
            
            }

        }
        catch(e){

            console.error(e);
        }

    }
}


Bem, agora vamos entender o código, inicialmente temos a função ionViewWillEnter(), ela é responsável por esperar a plataforma carregar para só então iniciar a página que o mapa vai ser mostrado. Em seguida, temos a função initPage(), ela vai de fato carregar o mapa baseado em nossa posição atual, para isso ela chama a função loadMap passando a nossa latitude e longitude. Nessa função loadMap, vamos definir algumas opções na let mapOptions, como por exemplo onde é o centro do mapa (No caso, nossa posição), o zoom e tipo. Além disso, também é definido um marcador com nossa posição na let marker, onde é definido a posição, o título e o ícone. A função loadPoints vai varrer o vetor de estabelecimentos e adiciona um marcador para cada um. A função addInfoWindow espera um clique sobre o marcador para mostrar, no nosso exemplo, o título do marcador, para isso recebe como parametros o marcador e uma content, que especifica o que vai ser mostrado. Além disso, temos a função checkNotification que verifica se estamos próximos de um estabelecimento usando a função getKm que calcula nossa distância para cada estabelecimento, se estivermos próximo de algum a função addNotification é chamada para mandar uma notificação.

Para mais informações e explicações mais detalhadas seguem alguns links úteis:

Documentação Google Maps JS API: [https://developers.google.com/maps/documentation/javascript/tutorial?hl=pt-br](https://developers.google.com/maps/documentation/javascript/tutorial?hl=pt-br)

Ionic Native (Geolocation): [https://ionicframework.com/docs/native/geolocation/](https://ionicframework.com/docs/native/geolocation/)

Vídeo explicativo: [https://www.youtube.com/watch?v=vhVwCZlqIL4&t=142s](https://www.youtube.com/watch?v=vhVwCZlqIL4&t=142s)

projeto: [https://1drv.ms/u/s!Ah1zFl7akMdrrj7oOM7iiRuNHrcO](https://1drv.ms/u/s!Ah1zFl7akMdrrj7oOM7iiRuNHrcO)
 


