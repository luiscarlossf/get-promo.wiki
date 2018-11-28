## Histórico de revisões deste documento
Data    | Versão | Descrição |  Autor    |
:--------: | :----------: | :-------------------------------:| :-----------: |
24/10/2018 | 1.0.0          |  Definição da 1ª iteração |  Luis Carlos |
07/11/2018 | 1.0.1          |  Adição da retrospectiva da 1ª iteração |  Luis Carlos |
09/11/2018 | 1.1.0          |  Definição inicial da 2ª iteração |  Luis Carlos |
11/11/2018 | 1.1.0          |  Finalização do plano da 2ª iteração |  Luis Carlos |
22/11/2018 | 1.1.1          |  Adição de retrospectiva da 2ª iteração |  Wesley, Victor, Matheus |
22/11/2018 | 1.1.1          |  Definição da 3ª iteração |  Wesley |
26/11/2018 | 1.1.2          |  Mudanças das tabelas |  Luis Carlos |
26/11/2018 | 1.1.3          |  Atualização da retrospectiva da 2ª iteração |  Luis Carlos |
28/11/2018 | 1.1.3          |  Atualização do documento |  Luis Carlos |

# 1ª Iteração

## Informações básicas
Descrição           | Valor      |
:-------------------: | :----------: |
**Número da iteração**  | 1          |
**Data de início**	    | 24/10/2018 |
**Data de término**	    | 07/11/2018 |
**Duração**            | 15 dias    |
**Pontos planejados**   | 28         |

## Papéis
Cada integrante do projeto terá a função de desenvolver e avaliar os códigos feitos (**Done**). No entanto, um integrante não pode revisar o código implementado por ele mesmo. 

Papel | Nome | Github |
| :------------: | :-------------: | :--------------: |
|Desenvolvedor e Avaliador  | Luis Carlos  | @luiscarlossf  |
|Desenvolvedor e Avaliador  | Matheus Alves  | @MatheusAlves98 |
|Desenvolvedor e Avaliador  | Victor Ramos  | @victrck |
|Desenvolvedor e Avaliador  | Wesley Rafael  | @wesleyrf10 |

## História Planejada
Iteração| Caso de Uso   | Pontos | Estimativa de Duração |  Responsável  | Finalizada? |
:---------: | :----: | :----------:  | :---------------------: | :-------------: | :-------: |
1ª Iteração | UC3  | 1           | 4 dias                | [Luis Carlos](http://github.com/luiscarlossf) | <ul><li>[x] ok </li></ul>|
1ª Iteração  | UC1  | 8           | 10 dias                |  [Matheus Alves](http://github.com/MatheusAlves98)| <ul><li>[ ] - </li></ul>|
1ª Iteração  | UC2  | 4           | 7 dias                | [Victor Ramos](http://github.com/victrck) | <ul><li>[ ] - </li></ul> |
1ª Iteração  | UC4  | 11          | 15 dias                | [Wesley Rafael](http://github.com/wesleyrf10) e [Victor Ramos](http://github.com/victrck)| <ul><li>[ ] - </li></ul> |
1ª Iteração  | UC6  | 3          | 5 dias                | [Luis Carlos](http://github.com/luiscarlossf) | <ul><li>[ ] - </li></ul> |

## Retrospectiva
### O que foi feito?
* Implementação da função de Logout (UC3 #13);
* Criação das interfaces de Cadastro de Usuário (UC1 #11), Logout (UC3 #13), Login(UC2 #12) e Remoção de Usuário (UC6 #15);
* Definição das classes básicas de usuários para interação com banco de dados (UC #14);
* Integração do projeto com o Travis;
* Criação do Diagrama de Classes.

### O que não foi feito?
* Implementação das funções de Gerenciamento dos Dados do Usuário (UC4 #14), Login(UC2 #12), Remoção de Usuário (UC6 #15), Cadastro de Usuário (UC1 #11);

### Dificuldades
* Definição do servidor, no sentido de saber o seu funcionamento; 
* Comunicação entre o grupo;
* Definição da estrutura do banco de dados, consequentemente, as classes necessárias para implementação dos casos de usos (por exemplo, é preciso de uma classe Usuário, quais atributos necessita? Quais propriedades? Onde definir a classe?);
* Não existia issues para nenhum dos problemas anteriores, daí junto com o problema de comunicação, ninguém sabia quem devia fazer e o quê. 


# 2ª Iteração
## Informações básicas
Descrição           | Valor      |
:-------------------: | :----------: |
**Número da iteração**  | 2          |
**Data de início**	    | 07/11/2018 |
**Data de término**	    | 21/11/2018 |
**Duração**            | 15 dias    |
**Pontos planejados**   | 89 pontos  |

## Papéis
Cada integrante do projeto terá a função de desenvolver e avaliar os códigos feitos (**Done**). No entanto, um integrante não pode revisar o código implementado por ele mesmo. 

Papel | Nome | Github |
| :------------: | :-------------: | :--------------: |
|Desenvolvedor e Avaliador  | Luis Carlos  | @luiscarlossf  |
|Desenvolvedor e Avaliador  | Matheus Alves  | @MatheusAlves98 |
|Desenvolvedor e Avaliador  | Victor Ramos  | @victrck |
|Desenvolvedor e Avaliador  | Wesley Rafael  | @wesleyrf10 |

## História Planejada
Iteração | Caso de Uso   | Pontos anteriores| Novos pontos | Responsável  | Finalizada? |
:----------: | :----: | :----------:  | :----------:  |:-------------: |  :------------: |
2ª Iteração | [UC11](https://github.com/luiscarlossf/get-promo/issues/16) | - | 11 | [Matheus Alves ](http://github.com/MatheusAlves98) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [UC7](https://github.com/luiscarlossf/get-promo/issues/18) | - |  9 | [ Luis Carlos ](http://github.com/luiscarlossf) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [UC10](https://github.com/luiscarlossf/get-promo/issues/21) | - |  3 | [ Wesley Rafael](http://github.com/wesleyrf10) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [UC13](https://github.com/luiscarlossf/get-promo/issues/23) | - | 6  | [Victor Ramos](http://github.com/victrck) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [#28](https://github.com/luiscarlossf/get-promo/issues/28) | - | 20 |  [ Wesley Rafael](http://github.com/wesleyrf10) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [#29](https://github.com/luiscarlossf/get-promo/issues/29) | - | 8  | [Matheus Alves ](http://github.com/MatheusAlves98)| <ul><li>[ ] - </li></ul> |
1ª Iteração | [UC1](https://github.com/luiscarlossf/get-promo/issues/11) | 8 | 8 |  [Matheus Alves](http://github.com/MatheusAlves98)| <ul><li>[x] ok </li></ul> | 
1ª Iteração | [UC2](https://github.com/luiscarlossf/get-promo/issues/12) | 4 | 10  | [Victor Ramos](http://github.com/victrck) | <ul><li>[x] ok </li></ul> |
1ª Iteração | [UC4](https://github.com/luiscarlossf/get-promo/issues/14) | 11 | 11 | [Wesley Rafael](http://github.com/wesleyrf10) e [Victor Ramos](http://github.com/victrck)| <ul><li>[ ] - </li></ul> |
1ª Iteração | [UC6](https://github.com/luiscarlossf/get-promo/issues/15) | 3 | 3   | [Luis Carlos](http://github.com/luiscarlossf) | <ul><li>[x] ok </li></ul> |

## Melhoramento
Para essa iteração, inserimos outras issues que não são diretamente casos de usos, como [#28](https://github.com/luiscarlossf/get-promo/issues/28) e [#29](https://github.com/luiscarlossf/get-promo/issues/29) para a criação de um servidor da aplicação e criação da tela principal da aplicação, respectivamente. Assim, resolvemos muitos dos problemas encontrados na primeira iteração. 

## Retrospectiva
### O que foi feito?
* Na parte do servidor, foram implementadas as funcionalidades necessárias para:
  * UC1 - Cadastro de Usuário (issue #11), incluindo seus fluxos principal e alternativo (checar email e apelido repetidos);
  * UC4 - Gerenciamento de Dados do Usuário (issue #14), com a função de atualizar os dados (senha, email,apelido, categorias favoritas etc.) do usuário com exceção da foto (ainda há indecisão de como lidar com imagens);
  * UC7 - Cadastro de Anúncio (issue #18). O servidor recebe requisições para cadastrar um anúncio. O fluxo alternativo também foi implementado no servidor (uma mensagem é devolvida se o anúncio for duplicado);
  * UC13 - Cadastro de Itens de Interesse (issue #23). O servidor é capaz de receber e executar requisições para cadastrar categorias de produtos no banco de dados;
  * UC2 - Login (issue #12). O servidor recebe email e senha do usuário e é capaz de devolver como resposta os dados do usuário, se tudo estiver correto, ou devolver mensagens de erro (senha incorreta, email não cadastrado).
  * Outras funcionalidades implementadas: Devolver anúncios de uma categoria específica, aplicação de uma senha na hash ao cadastrar e verificação por hash ao fazer login;
* Diagrama de fluxo de telas do aplicativo;

### O que não foi feito?
* Wesley: Implementação das telas de Gerenciamento de Dados de Usuário (UC4) e de Solicitação da Mudança de Permissão (UC10);
* Victor: Cadastro de Interesses(UC13), primeiramente foi decidido fazer um cadastro de interesse de acordo com categorias já pré definidas, mas devido ao tempo iremos implementar somente o cadastro de categorias(ou interesses). Essas mudanças e a falta de comunicação da equipe ocasionou o atraso na conclusão do caso de uso;
* Matheus: Integração da tela inicial com o bd e merge com o dev.
* Luis: Finalização da [UC7](https://github.com/luiscarlossf/get-promo/issues/18)

### Dificuldades
* Falta de conhecimento de JavaScript e do módulo Sequelize do NodeJS;
* Devido ao tempo, o caso de uso UC13 - Cadastro de Itens de Interesse foi simplificado. Agora não terão mais subdivisões em cada categoria, apenas categorias simples.
* Aconteceu o problema no merge com o dev do uc1 e uc11 por conta de um erro que aparecia sempre que eu(matheus) tentava rodar o projeto a 1 vez, mas sem fazer nenhuma mudança ele funcionava normalmente depois de uma atualização. Não sei se é bug ou eu estou fazendo algo errado.
* Falta de conhecimento com manipulação do Google Maps

# 3ª Iteração
## Informações básicas
Descrição           | Valor      |
:-------------------: | :----------: |
**Número da iteração**  | 3          |
**Data de início**	    | 23/11/2018 |
**Data de término**	    | 05/11/2018 |
**Duração**            | 11 dias    |
**Pontos planejados**   | -- pontos  |

## Papéis
Cada integrante do projeto terá a função de desenvolver e avaliar os códigos feitos (**Done**). No entanto, um integrante não pode revisar o código implementado por ele mesmo. 

Papel | Nome | Github |
| :------------: | :-------------: | :--------------: |
|Desenvolvedor e Avaliador  | Luis Carlos  | @luiscarlossf  |
|Desenvolvedor e Avaliador  | Matheus Alves  | @MatheusAlves98 |
|Desenvolvedor e Avaliador  | Victor Ramos  | @victrck |
|Desenvolvedor e Avaliador  | Wesley Rafael  | @wesleyrf10 |

## História Planejada
Iteração | Caso de Uso   | Pontos anteriores| Novos pontos | Responsável  | Finalizada? |
:----------: | :----: | :----------:  | :----------:  |:-------------: |  :------------: |
2ª Iteração | [UC11](https://github.com/luiscarlossf/get-promo/issues/16) | 11 | 11 | [Matheus Alves ](http://github.com/MatheusAlves98) | <ul><li>[x] ok </li></ul> |
2ª Iteração | [#29](https://github.com/luiscarlossf/get-promo/issues/29) | 8 | 8  | [Matheus Alves ](http://github.com/MatheusAlves98)| <ul><li>[x] ok </li></ul> |
2ª Iteração | [UC10](https://github.com/luiscarlossf/get-promo/issues/21) | 3 |  3 | [ Wesley Rafael](http://github.com/wesleyrf10) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [#28](https://github.com/luiscarlossf/get-promo/issues/28) | 20 | 20 |  [ Wesley Rafael](http://github.com/wesleyrf10) | <ul><li>[x] ok - </li></ul> |
1ª Iteração | [UC4](https://github.com/luiscarlossf/get-promo/issues/14) | 11 | 11 | [Wesley Rafael](http://github.com/wesleyrf10) | <ul><li>[ ] - </li></ul> |
3ª Iteração | [UC8](https://github.com/luiscarlossf/get-promo/issues/19) | -  | 15 | [--]() | <ul><li>[ ] - </li></ul> |
3ª Iteração | [UC12](https://github.com/luiscarlossf/get-promo/issues/22) | -  | 17 | [Luis Carlos](https://github.com/luiscarlossf) | <ul><li>[ ] - </li></ul> |
2ª Iteração | [UC13](https://github.com/luiscarlossf/get-promo/issues/23) | 6  | 6 | [Victor Ramos](https://github.com/victrck) | <ul><li>[ ] - </li></ul> |
3ª Iteração | [UC14](https://github.com/luiscarlossf/get-promo/issues/24) | -  | 15 | [--]() | <ul><li>[ ] - </li></ul> |
2ª Iteração | [UC7](https://github.com/luiscarlossf/get-promo/issues/18) | 9  |  17 | [ Luis Carlos ](http://github.com/luiscarlossf) | <ul><li>[ ] - </li></ul> |


