##Primeiros Passos
Para emular o aplicativo em um simulador Android ou em seu próprio celular primeiro devemos instalar na pasta do projeto a platafarmo Android. Veja abaixo como fazer.

###Criando Plataforma
Para criar a plataforma android vá ao prompt de comando e siga ao diretório raiz do seu projeto. Em seguida digite os comandos abaixo na sequência em que eles estão listados.<br>
`$ ionic platform add android`<br>
`$ ionic build android`<br>

Pronto uma pasta chamada _platforms_ foi criada na raiz do seu projeto. 

###Emulando em um simulador Android
Para emular no computador basta digitar o comando `$ ionic run android` no prompt de comando (lembre-se de estar dentro da pasta do seu projeto no cmd). Mas nem eu, nem o site do Ionic recomendamos essa opção. O Simulador é muito lento e é muito mais legal ver funcionando no dispositivo móvel.

###Emulando no seu celular
Então, se quiser emular direto no seu dispositivo, primeiro siga os passos abaixo no seu dispositivo mobile:
* Primeiro você precisa ativar a opção de desenvolvedor. Para isso vá em Settings > About Phone (ou Configurações > Sobre o Telefone) e vá ao último campo _Build Number_. Selecione esse campo sete vezes seguidas, a medida que for apertando aparecerá uma contagem em cima. Pronto agora apareceu a opção de desenvolvedor no menu de configurações acima de sobre o telefone.
* Próximo passo é escolher a opção de desenvolvedor e ativar esta opção. Em seguida vá mais um pouco pra baixo na página e habilite a opção de _usb debugging_, sem essa opção ativada seu dispositivo não irá permitir a instalação remota de um apk.
*Conecte seu celular ao computador via usb.
* Agora quando executar o comando `$ ionic run android` novamente, a sua aplicação será emulada direto no seu dispositivo.