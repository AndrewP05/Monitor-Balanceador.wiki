# Diagrama de Clases - Monitor

## Descripción General

El módulo Monitor es responsable de supervisar el estado de los servidores configurados, verificar su disponibilidad y reiniciarlos cuando sea necesario. Este componente es crucial para mantener la alta disponibilidad del sistema.

## Estructura del Diagrama

![image](https://github.com/user-attachments/assets/1141f6e0-4bad-4533-9dec-e99fb1de36fe)

El diagrama UML representa la clase `Monitor` dentro de su propio paquete, junto con las dependencias a bibliotecas externas.

### Clase Monitor

La clase `Monitor` implementa la funcionalidad de monitoreo y recuperación automática de servidores.

#### Atributos
- **config**: Instancia de `configparser.ConfigParser` que almacena la configuración cargada desde un archivo.
- **current_interval**: Entero que define el intervalo de tiempo (en minutos) entre verificaciones de estado.

#### Métodos
- **__init__(config_file: str)**: Constructor que inicializa el monitor con un archivo de configuración.
- **servidor_corriendo(host: str, port: int, timeout: int = 2)**: Verifica si un servidor está en funcionamiento intentando establecer una conexión.
- **restablecer_servidor(command: str)**: Ejecuta un comando para reiniciar un servidor que no responde.
- **actualizar_estado_servidores()**: Comprueba el estado de todos los servidores configurados y actualiza el archivo JSON con los servidores activos.
- **job()**: Método que se ejecuta según la programación establecida.
- **run()**: Inicia el bucle principal de monitoreo.

## Relaciones y Dependencias

El Monitor utiliza varias bibliotecas estándar de Python:

- **configparser**: Para leer y analizar el archivo de configuración.
- **schedule**: Para programar la ejecución periódica de tareas.
- **time**: Para gestionar pausas en la ejecución.
- **subprocess**: Para ejecutar comandos externos (reinicio de servidores).
- **socket**: Para verificar la disponibilidad de los servidores mediante conexiones.
- **json**: Para guardar la información de servidores activos en formato JSON.

## Ejemplo de Configuración

Para utilizar el Monitor, es necesario un archivo de configuración. Ejemplo de `config.ini`:

```ini
[DEFAULT]
monitor_interval = 5

[Servidor1]
host = localhost
port = 5000
server_command = python servidor.py

[Servidor2]
host = localhost
port = 5001
server_command = python servidor_secundario.py

## Integración con el Sistema

El Monitor funciona como un componente independiente que complementa la arquitectura del servidor. Mientras que el servidor maneja las solicitudes de los clientes, el Monitor garantiza que el servicio esté siempre disponible, actuando como un supervisor del sistema.


# Balanceador
![image](https://github.com/user-attachments/assets/9c7bd2ea-28b5-4403-af4f-342894fac874)