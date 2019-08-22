## Primeiros Passos
Para emular o aplicativo em um simulador Android ou em seu próprio celular primeiro devemos instalar na pasta do projeto a platafarmo Android. Veja abaixo como fazer.

### Criando Plataforma
Para criar a plataforma android vá ao prompt de comando e siga ao diretório raiz do seu projeto. Em seguida digite os comandos abaixo na sequência em que eles estão listados.<br>
`$ ionic platform add android`<br>
`$ ionic build android`<br>

Pronto uma pasta chamada _platforms_ foi criada na raiz do seu projeto. 

### Emulando em um simulador Android
Para emular no computador basta digitar o comando `$ ionic run android` no prompt de comando (lembre-se de estar dentro da pasta do seu projeto no cmd). Mas nem eu, nem o site do Ionic recomendamos essa opção. O Simulador é muito lento e é muito mais legal ver funcionando no dispositivo móvel.

### Emulando no seu celular
Então, se quiser emular direto no seu dispositivo, primeiro siga os passos abaixo no seu dispositivo mobile:
* Primeiro você precisa ativar a opção de desenvolvedor. Para isso vá em Settings > About Phone (ou Configurações > Sobre o Telefone) e vá ao último campo _Build Number_. Selecione esse campo sete vezes seguidas, a medida que for apertando aparecerá uma contagem em cima. Pronto agora apareceu a opção de desenvolvedor no menu de configurações acima de sobre o telefone.
* Próximo passo é escolher a opção de desenvolvedor e ativar esta opção. Em seguida vá mais um pouco pra baixo na página e habilite a opção de _usb debugging_, sem essa opção ativada seu dispositivo não irá permitir a instalação remota de um apk.
* Conecte seu celular ao computador via usb.
* Agora quando executar o comando `$ ionic run android` novamente, a sua aplicação será emulada direto no seu dispositivo.

### Gerando arquivo Apk
Uma opção mais complexa para testar o aplicativo em Android seria utilizando um arquivo de instalação. Mas antes de tudo certifique-se de atualizar o seu dispositivo android para permitir instalações vindas de arquivos externos. Veja abaixo um passo a passo de gerar o apk e de autorizar seu dispositivo.

#### Como criar um apk
##### 1) Remover o plugin "cordova-plugin-console"
Este plugin é usado para debug. Como não queremos este plugin no apk devemos removê-lo do projeto antes de qualquer coisa. Portanto abra o prompt de comando e vá a raiz da sua aplicação, em seguida execute o comando abaixo.

`$ cordova plugin rm cordova-plugin-console`

##### 2) Gerar uma release build
Para gerar a primeira imagem apk do nosso app devemos executar o comando abaixo, também dentro da raiz do diretório da aplicação.

`$ cordova build --release android`

Entretanto o arquivo gerado deste comando é um apk não assinado. Para autenticar nossa aplicação precisaremos gerar uma chave de segurança que será usada para assinar essa primeira imagem (android-release-unsigned.apk) e então gerar uma versão autenticada da nossa aplicação, que poderá então ser usada para download e instalação.

##### 3) Criar uma chave de autenticação
Digite os comandos abaixo:

`$ keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000`

Neste comando a chave será gerada no diretório em que você estiver no cmd, eu aconselho a escolher a pasta **C:\$\[pastaDoProjeto]\platforms\android\build\outputs\apk** porque é nesta pasta que foi criada a versão não autenticada do seu apk. Entretanto é altamente recomendado que você salve essa chave em algum lugar seguro e onde você não a perca pois sem ela não conseguirá autenticar as atualizações futuras. Mas como o proximo passo exige o arquivo anterior e essa chave deixe tudo no mesmo lugar por enquanto. Obs.: Se der alguma mensagem de não conheço esse tal de keytool e você estiver no Windows, pode apostar que é porque ele não consta no PATH do Windows (que tortura isso gente). O mesmo se aplica para os próximos comandos. Só caçar esses arquivos no seu pc e adicionar ao path que resolve. Continuando...

##### 4) Assinando o arquivo .apk
Para assinar basta digitar o comando abaixo:

`$ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore android-release-unsigned.apk alias_name`

,onde **my-release-key.keystore** é sua chave de autenticação e **android-release-unsigned.apk** é sua versão não autenticada do apk. Esse comando só funcionou comigo quando os dois srquivos estavam na mesma pasta, por isso disse no passo anterior para criar a chave na mesma pasta que foi criado o arquivo apk.

##### 5) Otimizando o apk
A ferramenta _zipalign_ pode ser encontrada em _/path/to/Android/sdk/build-tools/VERSION/zipalign_ Eu sofri pra achar essa pasta então vou dar uma dica, fica em _Users/SeuUser/AppData_ só que essa pasta não é visivel. Então eu abri o executar e colei o caminho, de AppData pra frente fui procurando. Isso só serve pra você indicar o caminho ao PATH, feito isso digite:

`$ zipalign -v 4 android-release-unsigned.apk NomeDesejadoAoArquivo.apk`

Pronto. Seu apk assinado e funcional foi criado. 

#### Autorizando seu dispositivo
* Vá em Configurações>Segurança em seu dispositivo Android.
* Em seguida procure a opção Fontes Desconhecidas (Unknown Sources) e habilite esta opção.
* Pronto agora basta fazer o download do arquivo apk gerado acima e clicar sobre ele para iniciar a instalação.