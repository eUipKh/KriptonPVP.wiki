# Información
Este parche fue creado para agregar nuevas funciones al plugin PreciousStones, como actualmente el plugin PreciousStones esta siendo mantenido por mi (wip) este parche será combinado con PreciousStones en el futuro para mejorar el rendimiento.

⠀

# Módulos
El plugin se encuentra dividido en módulos, como fue mencionado al inicio esto no es más que una simple guía ya que la información mas detallada e importante se encuentra documentada en los archivos de configuración.

⠀

## **Ahora una breve descripción de las funciones de cada uno de los módulos:**

### **SIGNS**
> Este módulo permite vender protecciones mediante carteles, el formatos para crear un cartel es el siguiente:

**Formato:**

![Formato](https://i.imgur.com/3A9jxDg.png)

**Ejemplo:**

![Ejemplo](https://i.imgur.com/tAl23zQ.png)

**Completo:**

![Completo](https://i.imgur.com/93SulkH.png)

⠀

### **LIST**
> Este modulo permite a los usuarios ver información de sus protecciones en el mundo en el que se encuentra.

⠀

### **TELEPORT**
> Este modulo permite a los usuarios teletransportarse sobre sus protecciones, si los bloques sobre la protección no son pasables los usuarios pueden forzar el teletransporte.

⠀

### **FLAGS**
> Este modulo permite a los usuarios ver y modificar las flags actuales de la protección en la que se encuentran, también es posible mediante un permiso editar protecciones ajenas.

⠀

# Comandos
Antes de comenzar aclarar unos puntos importantes para entender el significado de algunos argumentos:

  * **[ ]** `Estos corchetes significa que el argumento es opcional.`
  * **<>** `Estas llaves significan que el argumento es obligatorio.`

Ahora pasamos a revisar el listado completo de comandos disponibles en el plugin:

## **`/kriptonps`** — Permiso: _`No tiene permiso requerido.`_
> Este es el comando principal del plugin, los argumentos son los siguientes:

* ### **`dev`**
  * **Descripción:** Ver descripción y creador del plugin.
  * **Permiso:** _`No tiene permiso requerido.`_

* ### **`reload`**
  * **Descripción:** Recargar las configuraciones y módulos del plugin.
  * **Permiso:** `kriptonps.reload`

* ### **`list`**
  * **Descripción:** Ver tus protecciones en el mundo actual.
  * **Permiso:** `kriptonps.list`

* ### **`teleport <id> [-f]`**
  * **Descripción:** Teletransportarse a una protección.
  * **Permiso:** `kriptonps.teleport`
  * **Permiso forced:** `kriptonps.teleport.forced`

* ### **`flags [-b]`**
  * **Descripción:** Ver las flags de la protección.
  * **Permiso:** `kriptonps.flags`
  * **Permiso bypass:** `kriptonps.flags.bypass`