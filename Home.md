##Como instalar o Ionic?
Instalar o Ionic é meio chatinho, pois requer uma série de outras pequenas instalações. Mas não é nada tão complicado, veja abaixo.

###Windows
Primeiro devemos instalar o [Git](http://http://git-scm.com/download/win). Próximo passo é a instalação do [NodeJS](https://nodejs.org/en/), sem ele a próxima etapa não poderá ser realizada. Ambas instalações são concluídas através dos arquivos fornecidos nos links acima. A próxima instalação deverá ser feita pelo prompt de comando. Digite o comando `$ npm install -g cordova ionic` para instalar a versão mais recente do [Cordova](http://cordova.apache.org/) e do [Ionic](http://ionicframework.com/docs/).

###Linux Ubuntu
Assim como no Windows tudo acima deverá ser instalado. Entretanto basta digitar a sequência de comandos:
* `sudo apt-get update`
* `sudo apt-get install git`
* `sudo apt-get install nodejs`
* `sudo apt-get install npm`
* `sudo npm install -g cordova ionic`

##Como criar meu primeiro projeto?
Iniciar uma aplicação com ionic é muito simples. Basta digitar dentro do diretório desejado o seguinte comando `$ ionic start [nome do projeto] [template]`. Onde [nome do projeto] pode ser qualquer nome desejado, e [template] pode ser substituído por algum template disponibilizado através deste [link](https://www.npmjs.com/package/ionic). Se quiser utilizar o template padrão (tabs) basta deixar em branco. Pronto sua primeira aplicação foi concluída. Para visualizar sua apresentação em uma janela web , mude para o diretório da sua aplicação e digite o comando `$ ionic serve -l` no terminal. Desta forma aparecerá uma janela com duas telas, dentro de cada tela estará a apresentação de como sua aplicação será na plataforma IOS, à esquerda, ou Android, à direita.

##Como foi criado este projeto?
Primeiramente criamos o projeto como explica acima, entretanto utilizamos o template _sidemenu_, que já providencia toda a estrutura para aplicativos com menu lateral. Desta forma o Ionic gera a pasta da aplicação com todas as subpastas necessárias ao projeto. A pasta que você irá utilizar o tempo todo é a pasta _www_. Dentro dela ficam os arquivos HTML, CSS e Javascript diretamente relacionados com a aparência e o funcionamento do seu app. As outras pastas e arquivos são utilizados para a simulação do app em plataformas android ou IOS e para configurações gerais.

####Estrutura das Pastas do Projeto
![EstruturaProjetoImg](https://github.com/LEDS/mapabem-mobile/blob/master/img wiki/estruturaprojeto.PNG)

####Estrutura da Pasta WWW
![EstruturaWWWImg](https://github.com/LEDS/mapabem-mobile/blob/master/img wiki/estruturawww.PNG)

##Proximos Passos
No menu ao lado estão alguns tópicos descrevendo com um pouco mais de detalhes alguns arquivos, configurações e desafios que tivemos ao longo do desenvolvimento deste projeto. Basta selecionar um tópico e explorar um pouco mais. Vamos lá?
