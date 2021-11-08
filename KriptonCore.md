Este es el plugin principal del servidor, se encuentra en todas las modalidades y se encarga de funciones que aplican a todas las modalidades.

***

## Módulos
El plugin se encuentra dividido en módulos que pueden ser desactivados o activados completa o parcialmente, como fue mencionado al inicio esto no es más que una simple guía ya que la información mas detallada e importante se encuentra documentada en los archivos de configuración.

⠀

**¿Cómo activar o desactivar un módulo completamente?**

Es muy simple, solo se debe ingresar al `config.yml`, buscar el módulo, cambiar el `enabled:` a **_true_** para activar o **_false_** para desactivar el módulo y finalmente utilizar el comando `/kriptoncore reload`.

⠀

**Ahora una breve descripción de las funciones de cada uno de los módulos:**

1. **PATCH**
> Son una serie de parches que se aplican en más de una modalidad, por esto son parte del core y no un plugin separado como sucede con otros parches.
> 
> * `vanish-world-change:` checkear si el usuario debería mantener el vanish al cambiar de mundo.
> * `end-gateway-suffocation:` teletransportar al usuario al bloque más alto cuando este usa un endgateway.
> * `chest-shop-confirmation:` agregar una confirmación al utilizar un ChestShop para evitar estafas molestas.

2. **ANVIL**
> Permite crear yunques de uso infinito, utilizado en zonas VIP con el fin de no tener que preocuparse de reponer yunques cada vez que se rompan.

3. **COMMAND**
> Este módulo cumple dos funciones importantes relacionadas con comandos en el servidor, estas son:
> * `blocker:` bloquear comandos y sintaxis (`/essestials:x`) de manera efectiva ya que, solo se agrega un comando para bloquear todas sus variables.
> * `tabcomplete:` encargado del autocompletado de comandos que se muestran a los usuarios, al igual que con el blocker solo es necesario agregar un comando y todas sus variantes son agregadas automáticamente.

4. **EMOJI**
> Función cosmética que permite a ciertos usuarios poder seleccionar un emoji, este puede ser utilizado en cualquier parte del plugin usando un placeholder y también en otros plugins usando el plugin PlaceholderAPI, actualmente se utiliza en el tabulador.

5. **HUB**
> Permite a los usuarios teletransportarse al lobby utilizando un comando, este comando puede tener o no un tiempo de calentamiento.

6. **META**
> Este modulo permite crear variables globales que luego pueden ser usados en cualquier parte del plugin usando un placeholder y también en otros plugins usando el plugin PlaceholderAPI, actualmente se utiliza para información mostrada en hologramas, scoreboard, etc. con el fin de actualizar la información rápidamente sin la necesidad de tener acceso al archivo de configuración.

7. **PHANTOM**
> Permite ciertos usuarios entrar a un modo libre de fantasmas, de esta forma los usuarios no necesitan estar durmiendo cada 3 días para librarse de esto.

8. **RESTART**
> Encargado de los reinicios automáticos de la modalidad, también cuenta con la función de poder desactivar plugins antes de mandar a los usuarios al lobby para asi evitar problemas con algunos plugins como el combat log y otros.

9. **TABLIST**
> Se encarga del tabulador de la modalidad, también cuenta con una función para miembros del staff donde pueden ver la cantidad de usuarios 
o miembros del staff que se encuentran ocultos en la modalidad.

10. **VOTE**
> Encargado de otorgar los premios cada vez que un usuario vota en alguna de las páginas asociadas y al mismo tiempo del vote party donde selecciona a un usuario aleatorio cada x cantidad de votos para dar un premio especial.

11. **WHITELIST**
> Este modulo fue creado para solucionar problemas con el sistema vanilla de whitelist que esta creado para funcionar con el servidor en online-mode generando problemas cuando esto no se cumple.

⠀

***

⠀

## Comandos
