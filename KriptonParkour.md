# Información
Este es el plugin que permite crear múltiples parkours en todas las modalidades, la primera versión de este plugin fue creada por IceYoukai y modificado por mi para adaptarlo a nuestro modo de funcionar, agregar más funciones y reducir el impacto al servidor.

El plugin requiere de una conexión a base de datos MySQL para funcionar, toda la información se encuentra disponible en el archivo de configuración.

Para poder jugar en los parkour se requiere que los usuarios tengan el permiso `kriptonparkour.can-play`, de todas formas este permiso es asignado por defecto.

⠀

# Carteles
El plugin cuenta con una función de carteles para poder ver tus estadísticas y para poder teletransportarse al spawn del parkour ingresado, estos carteles se crean de la siguiente forma y requieren que el usuario que los crea tenga el permiso `kriptonparkour.create-sign`:

**Formato:**

![Formato](https://i.imgur.com/3A9jxDg.png)

**Ejemplo:**

![Ejemplo](https://i.imgur.com/tAl23zQ.png)

**Completo:**

![Completo](https://i.imgur.com/93SulkH.png)


⠀

# Comandos
Antes de comenzar aclarar unos puntos importantes para entender el significado de algunos argumentos:

  * **[ ]** `Estos corchetes significa que el argumento es opcional.`
  * **<>** `Estas llaves significan que el argumento es obligatorio.`
  * **-s** `Este argumento opcional significa que tu nombre no será enviado al usuario al momento de ejecutar el comando.`

Ahora pasamos a revisar el listado completo de comandos disponibles en el plugin:

## **`/kriptonparkour`** — Permiso: `kriptonparkour.core`
> Este es el comando principal del plugin, los argumentos son los siguientes:

* ### **`dev`**
  * **Descripción:** Ver descripción y creador del plugin.
  * **Permiso:** _`No tiene permiso requerido.`_

* ### **`help`**
  * **Descripción:** Ver página descriptiva de comandos.
  * **Permiso:** `kriptonparkour.core`

* ### **`reload`**
  * **Descripción:** Recargar las configuraciones del plugin.
  * **Permiso:** `kriptonparkour.core.reload`

* ### **`list`**
  * **Descripción:** Ver todos los parkours creados.
  * **Permiso:** `kriptonparkour.core.list`

* ### **`info <parkour>`**
  * **Descripción:** Ver la información del parkour.
  * **Permiso:** `kriptonparkour.core.info`

* ### **`create <parkour>`**
  * **Descripción:** Crear un parkour con la id ingresada.
  * **Permiso:** `kriptonparkour.core.create`

* ### **`remove <parkour>`**
  * **Descripción:** Remover el parkour con la id ingresada.
  * **Permiso:** `kriptonparkour.core.remove`

* ### **`toggle <parkour>`**
  * **Descripción:** Habilitar o deshabilitar el parkour ingresado
  * **Permiso:** `kriptonparkour.core.toggle`

* ### **`players <parkour>`**
  * **Descripción:** Ver los jugadores del parkour ingresado.
  * **Permiso:** `kriptonparkour.core.players`

* ### **`setname <parkour> <nombre>`**
  * **Descripción:** Cambiar el nombre visible del parkour.
  * **Permiso:** `kriptonparkour.core.setname`

* ### **`setcooldown <parkour> <minutos>`**
  * **Descripción:** Cambiar el tiempo de espera para los premios del parkour.
  * **Permiso:** `kriptonparkour.core.setcooldown`

* ### **`setfireworks <parkour> <número>`**
  * **Descripción:** Asignar la cantidad de fireworks que se lanzan al para el parkour.
  * **Permiso:** `kriptonparkour.core.setfireworks `

* ### **`setbroadcast <parkour> <true/false>`**
  * **Descripción:** Cambiar si el parkour debería o no anunciar cada vez que es completado.
  * **Permiso:** `kriptonparkour.core.setbroadcast`

* ### **`sethologram <parkour>`**
  * **Descripción:** Colocar el holograma de tops del parkour en el lugar que estas parado.
  * **Permiso:** `kriptonparkour.core.sethologram`

* ### **`removehologram <parkour>`**
  * **Descripción:** Eliminar el holograma de tops del parkour ingresado.
  * **Permiso:** `kriptonparkour.core.removehologram`

* ### **`setstart <parkour>`**
  * **Descripción:** Colocar el inicio del parkour en el lugar que estas parado.
  * **Nota:** Es importante que mires a la dirección correcta ya que este será checkpoint inicial.
  * **Permiso:** `kriptonparkour.core.setstart`

* ### **`setend <parkour>`**
  * **Descripción:** Colocar el final del parkour en el lugar que estas parado.
  * **Permiso:** `kriptonparkour.core.setend`

* ### **`addcheckpoint <parkour>`**
  * **Descripción:** Agregar un checkpoint al parkour en el lugar que estas parado.
  * **Nota:** Es importante que mires a la dirección correcta ya que esa será utilizada para el teletransporte.
  * **Permiso:** `kriptonparkour.core.addcheckpoint`

* ### **`setcheckpoint <parkour> <número>`**
  * **Descripción:** Modificar el checkpoint del parkour al lugar estas parado.
  * **Nota:** Es importante que mires a la dirección correcta ya que esa será utilizada para el teletransporte.
  * **Permiso:** `kriptonparkour.core.setcheckpoint`

* ### **`removecheckpoint <parkour> <número>`**
  * **Descripción:** Remover el checkpoint ingresado del parkour.
  * **Permiso:** `kriptonparkour.core.removecheckpoint`

* ### **`addreward <parkour> <reward>`**
  * **Descripción:** Vincular el reward ya creado con el parkour.
  * **Permiso:** `kriptonparkour.core.addreward`

* ### **`removereward <parkour> <reward>`**
  * **Descripción:** Desvincular el reward ya creado con el parkour.
  * **Permiso:** `kriptonparkour.core.addreward`

⠀

## **`/parkourreward`** — Permiso: `kriptonparkour.reward`
> Este es el comando de los rewards, los argumentos son los siguientes:

* ### **`help`**
  * **Descripción:** Ver página descriptiva de comandos.
  * **Permiso:** `kriptonparkour.reward`

* ### **`list`**
  * **Descripción:** Ver todos los rewards creados.
  * **Permiso:** `kriptonparkour.reward.list`

* ### **`info <reward>`**
  * **Descripción:** Ver la información del reward.
  * **Permiso:** `kriptonparkour.reward.info`

* ### **`create <reward>`**
  * **Descripción:** Crear un reward con la id ingresada.
  * **Permiso:** `kriptonparkour.reward.create`

* ### **`remove <reward>`**
  * **Descripción:** Remover el reward con la id ingresada.
  * **Permiso:** `kriptonparkour.reward.remove`

* ### **`toggle <reward>`**
  * **Descripción:** Habilitar o deshabilitar el reward ingresado.
  * **Permiso:** `kriptonparkour.reward.toggle`

* ### **`setfirsttime <reward> <true/false>`**
  * **Descripción:** Cambiar si el reward solo debe ser asignado si el parkour se completa por primera vez.
  * **Permiso:** `kriptonparkour.reward.setfirsttime`

* ### **`setchance <reward> <número del 1.0 al 100.0>`**
  * **Descripción:** Asignar el chance de poder ganar este reward.
  * **Permiso:** `kriptonparkour.reward.setchance`

* ### **`setchance <reward> <número del 1.0 al 100.0>`**
  * **Descripción:** Asignar el chance de poder ganar este reward.
  * **Permiso:** `kriptonparkour.reward.setchance`

* ### **`setcommand <reward> <comando>`**
  * **Descripción:** Asignar el comando que será ejecutado al conseguir este reward.
  * **Nota:** La variable {PLAYER} se reemplaza por el nombre del usuario.
  * **Permiso:** `kriptonparkour.reward.setcommand`

⠀

## **`/parkourstats`** — Permiso: `kriptonparkour.stats`
> Este es el comando de las estadísticas, los argumentos son los siguientes:

* ### **`-other <usuario> <parkour>`**
  * **Descripción:** Ver las estadísticas de un usuario.
  * **Permiso:** `kriptonparkour.stats.others`

* ### **`-delete <usuario> <parkour>`**
  * **Descripción:** Borrar las estadísticas de un usuario.
  * **Permiso:** `kriptonparkour.stats.delete`

* ### **`<parkour>`**
  * **Descripción:** Ver tus estadísticas en el parkour.
  * **Permiso:** `kriptonparkour.stats.self`

⠀

## **`/parkourtop`** — Permiso: `kriptonparkour.top`
> Este es el comando de los tops, los argumentos son los siguientes:

* ### **`<parkour> [página]`**
  * **Descripción:** Ver el top 100 del parkour ingresado.
  * **Permiso:** `kriptonparkour.top`

⠀

## **`/parkourleave`** — Permiso: `kriptonparkour.leave`
> Este es el comando de los tops, los argumentos son los siguientes:

* ### **_`*Sin argumentos*`_**
  * **Descripción:** Abandonar el parkour que estas jugando.
  * **Permiso:** `kriptonparkour.leave`

* ### **`<usuario> [-s]`**
  * **Descripción:** Forzar a un usuario a abandonar el parkour.
  * **Permiso:** `kriptonparkour.leave.others`

⠀

## **`/parkourspawn`** — Permiso: `kriptonparkour.spawn`
> Este es el comando de los tops, los argumentos son los siguientes:

* ### **`<parkour>`**
  * **Descripción:** Teletransportarse al spawn del parkour ingresado.
  * **Permiso:** `kriptonparkour.spawn`
  * **Permiso bypass cooldown:** `kriptonparkour.spawn.bypass`

* ### **`<parkour> <usuario> [-s]`**
  * **Descripción:** Teletransportar a otro usuario al spawn del parkour ingresado.
  * **Permiso:** `kriptonparkour.spawn.others`