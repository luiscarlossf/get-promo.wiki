# Dependências 
Instalação necessária:
* NodeJS
* NPM
* Git
* Cordova
* Ionic

Instalação opcional:
* Atom + pluggins


[Download NodeJS + NPM](https://nodejs.org)

PS: Este procedimento também irá realizar a instalação do NPM (Node Package Manager), um gerenciador de módulos JavaScript necessário para realizar a instalação do Ionic.

[Download GIT](https://git-scm.com/downloads)

Após instação do NodeJS, NPM e GIT, digite o seguinte comando no CMD ou terminal (Lembre de dar permissões de administrador no CMD)

	`npm install -g cordova ionic`

Caso encontrem problemas durante a instalação, o link a seguir descreve com mais detalhes a instalação para ubuntu.
	[Install ionic on Ubuntu](https://forum.ionicframework.com/t/install-ionic-on-ubuntu-14-04/50270)

Opcional:

[Download do Atom text editor](https://atom.io/)

Na barra de acesso superior do atom:
Packages > Settings View > Install Packages/Themes
Busque por esses 4 Pacotes:

	* platformio-ide-terminal - Terminal dentro do Atom
        * atom-typescript - Reconhecer a linguaguem TypeScript
        * ionic-preview - Previsão do app em tempo real no Atom
        * autocomplete-ionic-framework - Suporte para escrita do código



----------------------------------------------------------------------------------------------------------------------

Exemplos de comando

	`ionic serve` - _Roda no navegador_
	`ionic g page login` - _Gera uma página de nome login_

[GitHub do projeto Eripigram - Allan Jheyson](https://github.com/allramos/ionic-eripi2017)

Dicas importantes

	[Docs](http://ionicframework.com/docs/)
	[Link com conceitos úteis](https://medium.com/ez-devs/come%C3%A7ando-com-ionic-2-e-angular-2-b73ab1b1e6e4)
	[Link com passo a passo desde instalação](https://tableless.com.br/criando-uma-aplicacao-movel-com-ionic-2-e-angular-2-em-dez-passos/)

	src > app > app.component.ts:
		Pode mudar página inicial
		Tem que declarar as páginas aqui dentro
		Declarar também dentro de app.module.ts

	`localhost:8010/ionic-lab` - _Para consultar até 3 emuladores diferentes_

	`ionic cordova run android` - _Executar no android conectado_