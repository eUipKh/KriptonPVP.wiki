# Información
Este parche fue creado para recalcular los permisos del plugin AutoSell cada vez que expira el rango temporal `votos` o el permiso temporal `autosell.toggle` de esta forma evitar que los usuarios se queden con la función autosell indefinidamente hasta un reinicio o estos se desconecten.

Todos los valores y mensajes son configurables en el archivo `config.yml` del plugin.

⠀

# Comandos
Antes de comenzar aclarar unos puntos importantes para entender el significado de algunos argumentos:

  * **[ ]** `Estos corchetes significa que el argumento es opcional.`
  * **<>** `Estas llaves significan que el argumento es obligatorio.`

Ahora pasamos a revisar el listado completo de comandos disponibles en el plugin:

## **`/revisarautosell`** — Permiso: `autosellpatch.use`
> Este es el comando principal del plugin, los argumentos son los siguientes:

### * **`<usuario> [true]`**
  * **Descripción:** Revisar autosell de usuario, usar **_true_** al final para recalcular.
  * **Permiso:** `autosellpatch.use`