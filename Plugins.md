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

* **EMOJI:** función cosmética que permite a ciertos usuarios poder seleccionar un emoji, este puede ser utilizado en cualquier parte del plugin usando una placeholder y también en otros plugins usando el plugin PlaceholderAPI, actualmente se utiliza en el tabulador.

* **HUB:**

* **META:**

* **PHANTOM:**

* **RESTART:**

* **TABLIST:**

* **VOTE:**

* **WHITELIST:**