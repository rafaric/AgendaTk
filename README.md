# AgendaTk - Agenda de Contactos

Una aplicación de escritorio para gestionar contactos usando Python, Tkinter y MySQL.

## Requisitos

- Python 3.x
- MySQL Server
- Librería `mysql-connector-python`

## Instalación

1. Instala la librería necesaria:
```bash
pip install mysql-connector-python
```

## Configuración de Base de Datos

Antes de ejecutar la aplicación, debes modificar el archivo `db.py` con los datos de tu servidor MySQL:

### Parámetros a modificar:

En las funciones `conectar_servidor()` y `conectar()`, actualiza estos valores:

```python
host="localhost"        # Cambia por la IP de tu servidor MySQL
user="root"            # Cambia por tu usuario de MySQL
password="newpassword" # Cambia por tu contraseña de MySQL
```

### Ejemplo de configuración:

```python
def conectar_servidor():
    return mysql.connector.connect(
        host="192.168.1.100",    # IP de tu servidor
        user="mi_usuario",       # Tu usuario
        password="mi_password"   # Tu contraseña
    )

def conectar():
    return mysql.connector.connect(
        host="192.168.1.100",    # IP de tu servidor
        user="mi_usuario",       # Tu usuario
        password="mi_password",  # Tu contraseña
        database="agenda_contactos",
    )
```

## Ejecución

Para iniciar la aplicación y mostrar la ventana:

```bash
python main.py
```

## Funcionalidades

- Agregar nuevos contactos
- Ver lista de contactos ordenada por apellido
- Eliminar contactos existentes
- Creación automática de base de datos y tabla

## Notas

- La aplicación creará automáticamente la base de datos `agenda_contactos` si no existe
- La tabla `agenda` se crea automáticamente al iniciar la aplicación
- Asegúrate de que tu servidor MySQL esté ejecutándose antes de iniciar la aplicación