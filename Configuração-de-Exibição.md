O **$ionicConfigProvider** é utilizado para alterar alguns detalhes de exibição, como transições, estilo de views, botões, scrolling, etc. Esta e outras informações foram traduzidas da documentação do site do [Ionic](http://ionicframework.com/docs/api/provider/$ionicConfigProvider/).

O código a seguir alteraria o comando especifico para se comportar da mesma maneira em todas as plataformas:

`$ionicConfigProvider.views.maxCache(10);`

Adicionalmente, cada plataforma pode ter suas próprias configurações utilizando a propriedade $ionicConfigProvider.platform. A configuração abaixo é aplicada apenas a dispositivos Android.

`$ionicConfigProvider.platform.android.views.maxCache(5);`

E alguns comandos mais utilizados:

* views.transition(transition)
* views.maxCache(maxNumber)
* views.forwardCache(value)
* scrolling.jsScrolling(value)
* backButton.icon(value)
* backButton.text(value)
* backButton.previousTitleText(value)
* form.checkbox(value)
* form.toggle(value)
* spinner.icon(value)
* tabs.style(value)
* tabs.position(value)
* templates.maxPrefetch(value)
* navBar.alignTitle(value)
* navBar.positionPrimaryButtons(value)
* navBar.positionSecondaryButtons(value)

Para exemplos de utilização acesse o [link](http://ionicframework.com/docs/api/provider/$ionicConfigProvider/).