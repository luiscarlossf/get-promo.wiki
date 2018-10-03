# Criando uma API RESTful com NodeJS e MongoDB

**REST** significa **Representational State Transfer.** Em português, **Transferência de Estado Representacional.** Trata-se de uma abstração da arquitetura da Web. Resumidamente, o REST consiste em princípios/regras/constraints que, quando seguidas, permitem a criação de um projeto com interfaces bem definidas. Desta forma, permitindo, por exemplo, que aplicações se comuniquem.

### Pré-requisitos:

- Instalar **NodeJS** (já apresentado na instalação do IONIC)
- Instalar **MongoDB** (Database)
- Instalar **Postman** (pode ser instalado como app no Google Chrome)

###  Instalação do MongoDB

Windows:

1. Acessar o seguinte link: https://www.mongodb.com/download-center#community

2. Clicar na aba Community Server, escolher a versão mais apropriada para seu sistema, faça o download e instale.

3. Abra o prompt de comando na raiz do sistema e execute o seguinte comando :  `md "\data\db" "\data\log"` 

4. Encontre o caminho da pasta **bin** no diretório de instalação do MongoDB. 

   Exemplo:  `C:\Program Files\MongoDB\Server\4.0\bin`

5. Pesquise "Editar as variáveis de ambiente do sistema" no menu Iniciar.

6. Clique em **Variáveis de Ambiente**

7. Selecione a variável **Path** e em seguida o botão **Editar...**

8. Clique em **Novo**, copie e cole o **caminho da pasta bin** acrescentando um \ no fim do caminho e clique em **OK** em todas as telas restantes.

9. Execute o comando `mongo --version` no terminal para verificar se está tudo correto.



Linux:

1. Open the Command-line terminal and import the public GPG key. Just run the following commands. Copy and paste ( note – it’s one line of code, not separate lines ) these commands in the terminal.

``sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6``

2. Next, we’ll create the “/etc/apt/sources.list.d/mongodb-org-3.4.list” list file ( note – it’s one line of code, not separate lines…so copy it all ).

``echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list``

3. Run the system update: ``sudo apt-get update``

Step 4: Finally, install the latest stable version of MongoDB.

``sudo apt-get install -y mongodb-org``

Step 5: After installation, create a directory with name “data” and sub-directory with name “db” inside you home directory. Otherwise, you may get problem with starting the MongoDB.

``sudo mkdir -p /data/db/``

Step 6: Give the directory “/data” enough permission

``sudo chmod -R 775 /data/``

Step 7: Create a configuration file with name “mongodb.service” to setup unit file.

``sudo touch /etc/systemd/system/mongodb.service``

Step 8: Open the above created file with a text editor of your choice. I prefer nano command line text editor.

``sudo nano /etc/systemd/system/mongodb.service``

Step 9 : Paste the following line of codes inside the editor and save this file.

```
[Unit]
Description=High-performance, schema-free document-oriented database
After=network.target

[Service]
User=mongodb
ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

[Install]
WantedBy=multi-user.target
```
Save the above file use “Ctrl+o” key. Then exit the “nano” editor using key – “Ctrl+x“.

Step 10: Finally, you can start the MongoDB server. Paste the following command.

``sudo systemctl start mongodb``

Step 11: You can check the running status of MongoDB server with the following command.

``sudo systemctl status mongodb``

_________

Se tudo estiver instalado corretamente, vamos dar início ao tutorial.

Iremos construir uma aplicação CRUD que gerencia tasks (tarefas). Cada Task possui "nome" (a descrição), a data de criação e um status (em andamento, finalizada, pendente).



### Organizando a Estrutura do Projeto

Crie uma pasta chamada **simpleapi**, abra o terminal de comando e vá para essa pasta. Digite  `npm init` , aperte enter até que apareça uma pergunta e responda **yes** no fim para concluir a criação do arquivo **package.json**.

Execute os seguintes comandos no prompt para instalação de módulos do NodeJS necessários para o tutorial:

```
npm install express --save 
npm install --save-dev nodemon
npm install body-parser
```

Crie uma nova pasta, chamada **api**, e dentro dessa pasta crie 3 novas: **controllers**, **models** e **routes**. Dentro da pasta controllers, crie o arquivo **todoListController.js** . Dentro da pasta models, crie o arquivo **todoListModel.js** . Dentro da pasta routes, crie o arquivo **todoListRoutes.js** .

A estrutura do projeto deve estar conforme a imagem abaixo:

![](https://i.imgur.com/8bTMjy6.png)

### Começando as modificações

Acesse o arquivo **package.json**, e modifique a seção **scripts** do arquivo, de modo que fique desta maneira:

```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "nodemon server.js"
  }
```

Acesse o arquivo **server.js** e o modifique com o seguinte código:

```javascript
var express = require('express'),
  app = express(),
  port = process.env.PORT || 8080;

app.listen(port);

console.log('todo list RESTful API server started on: ' + port);
```

No prompt de comando, digite `npm run start` e verifique se a saída é essa: 

*todo list RESTful API server started on: 3000*

Se estiver tudo ok, minimize a janela do prompt de comando.



### Configurando Models

Abra uma nova janela do prompt de comando  e execute o seguinte comando:

``npm install mongoose --save``

O Mongoose, módulo do NodeJS instalado anteriormente, será usado para interagir com uma instância do banco de dados. Vá até o arquivo **todoListModel.js** e copie e cole o seguinte código:

```javascript
'use strict';
var mongoose = require('mongoose');
var Schema = mongoose.Schema;


var TaskSchema = new Schema({
  name: {
    type: String,
    required: 'Kindly enter the name of the task'
  },
  Created_date: {
    type: Date,
    default: Date.now
  },
  status: {
    type: [{
      type: String,
      enum: ['pending', 'ongoing', 'completed']
    }],
    default: ['pending']
  }
});

module.exports = mongoose.model('Tasks', TaskSchema);
```

O Schema acima define os dados que serão salvos no banco de dados. Será um conjunto de tarefas, que possuem um nome, uma data de criação e um status (pendente, em andamento e finalizada).



### Configurando Routes

**Routes** são as formas nas quais uma aplicação responde à requisição de clientes. 

No exemplo desse tutorial, serão definidas duas rotas ('/tasks' e '/tasks/taskId'). '/tasks' possui dois métodos (GET e POST) e 'tasks/taskId' possui os métodos, GET, PUT e DELETE.

Copie e cole o seguinte código no arquivo **todoListRoutes.js**:

```javascript
'use strict';
module.exports = function(app) {
  var todoList = require('../controllers/todoListController');

  // todoList Routes
  app.route('/tasks')
    .get(todoList.list_all_tasks)
    .post(todoList.create_a_task);

  app.route('/tasks/:taskId')
    .get(todoList.read_a_task)
    .put(todoList.update_a_task)
    .delete(todoList.delete_a_task);
};
```

Como pode-se perceber no código acima, foi criado um require do arquivo **todoListController** para que os controllers fiquem responsáveis em lidar com as requisições.



### Configurando Controllers

Copie e cole o seguinte código no arquivo **todoListController.js**:

```javascript
'use strict';
var mongoose = require('mongoose'),
  Task = mongoose.model('Tasks');

exports.list_all_tasks = function(req, res) {
  Task.find({}, function(err, task) {
    if (err)
      res.send(err);
    res.json(task);
  });
};

exports.create_a_task = function(req, res) {
  var new_task = new Task(req.body);
  new_task.save(function(err, task) {
    if (err)
      res.send(err);
    res.json(task);
  });
};

exports.read_a_task = function(req, res) {
  Task.findById(req.params.taskId, function(err, task) {
    if (err)
      res.send(err);
    res.json(task);
  });
};

exports.update_a_task = function(req, res) {
  Task.findOneAndUpdate({_id: req.params.taskId}, req.body, {new: true}, function(err, task) {
    if (err)
      res.send(err);
    res.json(task);
  });
};

exports.delete_a_task = function(req, res) {
  Task.remove({
    _id: req.params.taskId
  }, function(err, task) {
    if (err)
      res.send(err);
    res.json({ message: 'Task successfully deleted' });
  });
};

```

Nesse controller, foram escritas 5 funções:

- **list_all_tasks** - retorna todas as tasks

- **create_a_task** - cria uma nova task

- **read_a_task** - retorna a task que possui o Id fornecido

- **update_a_task** - modifica aspectos de uma task que possui o Id fornecido

- **delete_a_task** - apaga a task que possui o Id fornecido



### Finalizando o servidor

Copie e cole o seguinte código no arquivo **server.js**:

```javascript
var express = require('express'),
  app = express(),
  port = process.env.PORT || 8080,
  mongoose = require('mongoose'),
  Task = require('./api/models/todoListModel'), //created model loading here
  bodyParser = require('body-parser');
  
// mongoose instance connection url connection
mongoose.Promise = global.Promise;
mongoose.connect('mongodb://localhost/Tododb'); 

app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());

var routes = require('./api/routes/todoListRoutes'); //importing route
routes(app); //register the route
app.listen(port);

console.log('todo list RESTful API server started on: ' + port);

```

Basicamente, o que está sendo feito no arquivo **server.js** é:

- A conexão com o banco de dados 
- A efetivação do *Model* criado 
- O registro das *Routes* criadas no servidor

Abra o terminal e digite o comando ``mongod`` (Windows) ou ``mongo`` (Linux) para iniciar o serviço de banco de dados.

Após iniciar o serviço de DB, reabra a janela do terminal onde o servidor foi executado pela primeira vez e digite **rs** (o servidor será reiniciado).



### Exemplos de Teste com Postman:

##### Listando Tasks:
![](https://imgur.com/q2RA40R.png)

##### Listando Task Específica:
![](https://imgur.com/TleiNlw.png)

##### Criando Tasks:
![](https://imgur.com/H6BVzFB.png)

##### Atualizando Task Específica:
![](https://imgur.com/uajOB7c.png)

##### Removendo Task Específica:
![](https://imgur.com/a7QxbQ5.png)



