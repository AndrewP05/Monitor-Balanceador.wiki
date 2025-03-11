
# Balanceador
![image](https://github.com/user-attachments/assets/9c7bd2ea-28b5-4403-af4f-342894fac874)

# Balanceador de Carga

## Descripción General

El módulo `LoadBalancer` es responsable de distribuir las conexiones de clientes entre múltiples servidores backend activos. Este componente implementa un balanceo de carga con sesiones persistentes (sticky sessions) y un algoritmo de round-robin para nuevos clientes, garantizando una distribución eficiente del tráfico.

## Estructura del Balanceador

La clase `LoadBalancer` gestiona todo el proceso de balanceo de carga con los siguientes componentes:

### Atributos
- **json_path**: Ruta al archivo JSON que contiene la información de servidores activos.
- **port**: Puerto en el que escucha el balanceador (por defecto 9000).
- **lock_file**: Mecanismo de bloqueo para garantizar la sincronización al acceder al archivo JSON.

### Métodos Principales
- **__init__(json_path, port)**: Constructor que inicializa el balanceador con los parámetros especificados.
- **seleccionar_servidor_least_connections()**: Selecciona el servidor con menor número de conexiones activas.
- **finalizar_conexion(servidor_key)**: Decrementa el contador de conexiones para un servidor cuando finaliza una conexión.
- **forward(src, dst)**: Reenvía datos entre sockets (cliente y servidor).
- **manejar_conexion(cliente_socket)**: Gestiona una nueva conexión entrante.
- **iniciar()**: Inicia el balanceador y comienza a escuchar conexiones.

## Funcionamiento

El balanceador opera siguiendo estos pasos:

1. **Inicialización**: El balanceador se inicia en el puerto configurado (9000 por defecto) y carga la información de los servidores activos desde el archivo JSON.

2. **Recepción de conexiones**: Cuando un cliente se conecta, el balanceador identifica al cliente mediante su dirección IP.

3. **Asignación de servidor**:
   - Si el cliente ya tiene una sesión asignada (sticky session), se verifica si ese servidor sigue activo:
     - Si está activo, se redirige al mismo servidor.
     - Si no está activo, se asigna un nuevo servidor mediante Least Connections.
   - Si es un nuevo cliente, se asigna un servidor mediante Least Connections.

4. **Actualización del contador**: Se incrementa el contador de conexiones para el servidor seleccionado.

5. **Proxy bidireccional**: Se establecen dos hilos para reenviar datos entre el cliente y el servidor asignado.

6. **Finalización**: Al cerrarse la conexión, se decrementa el contador de conexiones del servidor.

## Estrategias de Balanceo

El balanceador implementa dos estrategias principales:

- **Sticky Sessions**: Mantiene la afinidad de sesión asignando al mismo cliente (identificado por IP) al mismo servidor mientras éste esté disponible.
  
- **Least Connections**: Para nuevos clientes o reasignaciones, se distribuyen las conexiones equitativamente entre los servidores.

## Gestión de Servidores Activos

El balanceador consulta el archivo `active_servers.json` generado por el Monitor para conocer qué servidores están activos y disponibles. Esto permite una integración perfecta entre el sistema de monitoreo y el balanceo de carga.

## Integración con el Sistema

El Balanceador complementa al Monitor para formar un sistema completo de alta disponibilidad:

- El **Monitor** verifica la disponibilidad de los servidores y actualiza `active_servers.json`.
- El **Balanceador** lee este archivo para distribuir el tráfico solo entre servidores activos.

Esta arquitectura garantiza que los clientes siempre sean dirigidos a servidores operativos, mejorando la experiencia del usuario y la confiabilidad del sistema.