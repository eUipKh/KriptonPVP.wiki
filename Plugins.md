## KriptonCore

Partiendo con el plugin principal, este corre en todas las modalidades y cuenta con distintos módulos que se encargan de algunas de las funciones más importantes del servidor, los módulos con los que cuenta el core son los siguientes:

* **PATCH:** son una serie de parches que se aplican en mas de una modalidad, por esto son parte del core y no un plugin separado como sucede con otros parches.
  * **vanish-world-change:** checkear si el usuario debería mantener el vanish al cambiar de mundo.
  * **end-gateway-suffocation:** teletransportar al usuario al bloque más alto cuando este usa un endgateway.
  * **chest-shop-confirmation:** agregar una confirmación al utilizar un ChestShop para evitar estafas molestas.


* **ANVIL:** permite crear yunques de uso infinito, utilizado para zonas VIP con el fin de no tener que preocuparse de reponerlos.

* **COMMAND:** este módulo cumple dos funciones importantes relacionadas con comandos en el servidor.
  * **blocker:** bloquear comandos y sintaxis (/essestials:x) de manera efectiva ya que solo se agrega un comando para bloquear todas sus variables.
  * **tabcomplete:** encargado del autocompletado de comandos que se muestran a los usuarios, al igual que con el blocker solo es necesario agregar un comando y todas sus variantes son agregadas automaticamente.

* **EMOJI:** función cosmética que permite a ciertos usuarios poder seleccionar un emoji, este puede ser utilizado en cualquier parte del plugin usando un placeholder y también en otros plugins usando el plugin PlaceholderAPI, actualmente se utiliza en el tabulador.

* **HUB:** permite a los usuarios teletransportarse al lobby utilizando un comando, este comando puede tener o no un cooldown.

* **META:** este modulo permite crear metas o variables globales que luego pueden ser usados en cualqueir parte del plugin usando un placeholder y también en otros plugins usando el plugin PlaceholderAPI, actualmente se utiliza para información mostrada en hologramas o scoreboard con el fin de actualizarla rápidamente sin la necesidad de tener acceso al archivo de configuración.

* **PHANTOM:** permite a los usuarios entrar a un modo libre de fantasmas, de esta forma los usuarios no necesitan estar durmiendo cada 3 días.

* **RESTART:** encargado de los reinicios automáticos de la modalidad, también cuenta con la función de poder desactivar plugins antes de mandar a los usuarios al lobby de esta forma evitar problemas con algunos plugins como el combat log y otros.

* **TABLIST:** se encarga del tabulador de la modalidad, tambien cuenta con una funcion para miembros del staff donde pueden ver la cantidad de usuarios en vanish.

* **VOTE:** encargado de otorgar los premios cada vez que un usuario vota en alguna de las páginas asociadas y al mismo tiempo del vote party donde selecciona a un usuario aleatorio cada x cantidad de votos.

* **WHITELIST:** es un sistema de whitelist custom, este modulo fue creado para solucionar problemas con el sistema vanilla de whitelist que esta creado para funcionar con el servidor en online-mode generando problemas cuando esto no se cumple.