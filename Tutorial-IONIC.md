# Windows
  * Faça o download do NodeJS em https://nodejs.org/en/download/.
  * Na instalação é necessário o NPM, não o remova.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/node-npm-selected.png)

* Com o Node instalado, agora vamos abrir o terminal e instalar o Ionic e o Cordova.

   ``npm install -g cordova``
 
   ``npm install -g ionic.``

![](https://i.imgur.com/fGg2BRj.jpg)

   ### Iniciaremos a configuração do ambiente para Android. Vamos instalar o Java JDK.
* Acesse o link http://www.oracle.com/technetwork/java/javase/downloads/index.html, selecione JDK download(Java SE 11), faça o download da versão compatível com seu SO (32 ou 64 bits). Veja o path de onde você instalou, será necessário no próximo passo.
* Agora vamos criar a variável JAVA_HOME no ambiente do windows, abra a tela de sistema com as teclas “windows + pause/break” ou vá em “painel de Controle / Sistema e Segurança / Sistema”.
* Clique em “Configurações avançadas do sistema”.
* Selecione Variáveis de ambiente.
* Selecione Nova variável de ambiente.
* Na nova janela, em nome da variável coloque JAVA_HOME, e no valor coloque o caminho onde você instalou o JDK. Por exemplo, C:\Program Files\Java\jdk1.8.0_65. Dê OK.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/configurando-variaveis-ambiente.png)

* Selecione a variável path, e clique em editar. Novamente irá abrir uma janela com os dados da variável, no campo valores da variável, vá até o final da string e adicione ;%JAVA_HOME%\bin. Não se esqueça do “;”.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/adicionando-bin-do-java-variaveis-ambiente.png)

* Com o Java configurado, agora precisamos do Apache Ant(1.10.X), o responsável por fazer o build de nosso aplicativo. Faça o download no link http://ant.apache.org/bindownload.cgi.

* Após concluído o download, extraia o diretório para a raiz de C:.
* Mais uma vez precisamos atualizar a variável path para acrescentar o Ant. Abra as variáveis de ambiente do windows novamente.
* Selecione Variáveis de ambiente.
* Selecione a variável path e clique em editar.
* Acrescente o caminho até a pasta bin do Ant, por exemplo ;C:\apache-ant-1.9.6\bin. Mais uma vez não se esqueça do “;”.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/inserindo-ant-variavel-ambiente.png)

* O próximo passo é a instalação do Android SDK, a API que fornece as bibliotecas e ferramentas necessárias para build, teste e debug para Android.
* Faça o download em http://developer.android.com/sdk/index.html#Other, selecione o .exe (Recommended).
* Após instalado, precisamos criar a variável ANDROID_HOME, necessária para o Cordova. Mais uma vez abra as variáveis de ambiente do windows.
* Selecione Variáveis de ambiente.
* Clique em Nova.
* Na nova janela em nome da variável coloque ANDROID_HOME, e no valor da variável coloque o caminho até a pasta android-sdk que você acabou de instalar, por exempo: C:\Android\android-sdk. Dê OK.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/variavel-android-home.png)

* Voltando às variáveis de ambiente, selecione a variável path, e clique em editar. Na nova janela no campo valor da variável, vá até o final da string e acrescente ;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools.
* Estamos quase lá, agora precisamos instalar os pacotes do android. Abra o arquivo SDK Manager.exe, localizado dentro da pasta android-sdk.
* Por padrão o Tools/Android SDK Tools já está instalado. Se por algum motivo ele não estiver marcado como instalado, selecione-o. Selecione também Tools/Android SDK Platform-tool, Tools/SDK build-tools (uma versão acima da 22), e na API selecione a mesma versão que você selecionou no Build Tools. Marque também Extras/Google USB Driver (necessário para debug direto no dispositivo), e clique em instalar.

![](http://www.tiagoporto.com/blog/wp-content/uploads/2015/12/androi-sdk-manager-panel.png)

### Ao final das instalações nosso ambiente Windows está configurado. 

# Linux(Ubuntu/Debian)
* Faça o download do NodeJS LTS com os seguintes comandos:

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`

`sudo apt-get install -y nodejs`

* Apos a instalação execute os seguintes comandos:

``sudo npm install -g cordova``

``sudo npm install -g ionic``
### Iniciaremos a configuração do ambiente para Android.
* Se você usa a versão 64 bits do Ubuntu/Debian, vai precisar instalar alguns pacotes 32 bits. 

`sudo apt-get install ia32-libs`
* Se voce usa o Ubuntu 13.04 ou mais atualizado, `ia32-libs` não está disponivel, então utilize o seguinte comando: 

`sudo apt-get install lib32z1 lib32ncurses5`

# Criando o projeto

* Para criar a estrutura inicial do projeto, vamos utilizar o gerador do Ionic CLI. Como o app é bastante simples, vamos utilizar o gerador blank do ionic.

`ionic start weather blank`

* Após isso vá na pasta do Projeto "weather", siga o seguinte caminho: "nome_do_projeto"/src/pages/home. Você verá o arquivo "home.html", abra o arquivo e cole o seguinte codigo: https://pastebin.com/GQC4Gtvs.

* Para executar, vá na pasta raiz do projeto criado, neste caso o nome do projeto é "weather" e digite o seguinte comando:

`ionic server`

* Agora so abrir o seguinte link no navegador: http://localhost:8102 e pronto!


