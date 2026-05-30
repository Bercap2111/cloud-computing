# Docker: Guía Conceptual Completa

## ¿Qué es Docker?

Docker es una plataforma de virtualización ligera basada en contenedores. Su objetivo es permitir que una aplicación se ejecute de forma consistente en cualquier entorno, independientemente del sistema operativo o configuración donde se despliegue.

Antes de Docker era común escuchar frases como:

> "En mi máquina funciona."

Esto ocurría porque cada entorno tenía versiones distintas de librerías, configuraciones o dependencias.

Docker resuelve este problema empaquetando la aplicación junto con todo lo necesario para ejecutarla.

---

# 1. Imagen (Image)

## Concepto

Una imagen es una plantilla inmutable que contiene todo lo necesario para ejecutar una aplicación.

Una imagen representa una fotografía completa de un entorno de ejecución en un momento determinado.

Contiene:

- Sistema operativo base.
- Dependencias.
- Librerías.
- Archivos de la aplicación.
- Configuraciones.
- Comandos de inicio.

Una imagen no está ejecutándose.

Es simplemente una definición de cómo debe verse un contenedor cuando sea creado.

## Características

### Inmutable

Una vez creada, una imagen no cambia.

Si necesitas modificar algo:

1. Modificas la configuración.
2. Construyes una nueva imagen.

Esto permite reproducibilidad y consistencia.

### Portable

La misma imagen puede ejecutarse en:

- Windows
- Linux
- MacOS
- Servidores en la nube

siempre que Docker esté instalado.

### Versionable

Las imágenes pueden tener versiones mediante tags.

Ejemplo:

```text
nginx:1.25
nginx:1.26
nginx:latest
```

Esto permite controlar exactamente qué versión de software se ejecuta.

## Analogía

Si una aplicación fuera una casa:

La imagen sería el plano arquitectónico.

Describe cómo construir la casa, pero todavía no existe físicamente.

---

# 2. Contenedor (Container)

## Concepto

Un contenedor es una instancia en ejecución de una imagen.

Cuando Docker toma una imagen y la ejecuta, crea un contenedor.

Es el entorno donde realmente vive y funciona la aplicación.

## Características

### Aislamiento

Cada contenedor posee:

- Procesos propios.
- Sistema de archivos propio.
- Configuración propia.
- Red propia.

Esto evita conflictos entre aplicaciones.

Por ejemplo:

```text
Contenedor A
└── Python 3.12

Contenedor B
└── Python 3.9
```

Ambos pueden coexistir sin problemas.

### Ligereza

A diferencia de una máquina virtual, un contenedor comparte el kernel del sistema operativo anfitrión.

Por ello consume menos recursos.

### Efímero

Un contenedor puede destruirse y recrearse rápidamente.

Su existencia no está pensada para ser permanente.

## Analogía

Si la imagen es el plano de una casa:

El contenedor es la casa ya construida y habitada.

---

# 3. Dockerfile

## Concepto

Un Dockerfile es un archivo de texto que contiene instrucciones para construir una imagen.

Representa el proceso de creación de un entorno de ejecución.

## Importancia

Permite:

- Automatización.
- Reproducibilidad.
- Versionado.
- Infraestructura como código.

Todo el entorno queda documentado en un archivo.

## Principio Fundamental

No construimos imágenes manualmente.

Construimos imágenes a partir de instrucciones declarativas.

## Flujo

```text
Dockerfile
     ↓
docker build
     ↓
Imagen
```

## Analogía

Es la receta de cocina.

La receta no es el plato.

La receta indica cómo preparar el plato.

---

# 4. Puertos (Ports)

## Concepto

Los puertos son mecanismos de comunicación entre procesos.

Toda aplicación que recibe solicitudes utiliza un puerto.

Por ejemplo:

```text
HTTP  → Puerto 80
HTTPS → Puerto 443
```

Dentro de Docker los contenedores tienen sus propios puertos internos.

Para acceder desde el exterior es necesario publicar esos puertos.

## Problema que Resuelven

Sin exponer puertos:

```text
Aplicación funcionando
      ↓
No accesible desde fuera
```

Con puertos:

```text
Usuario
    ↓
Puerto Host
    ↓
Puerto Contenedor
```

## Analogía

Un edificio puede tener muchas oficinas.

El puerto es el número de oficina que permite encontrar a quién queremos visitar.

---

# 5. Volúmenes (Volumes)

## Concepto

Los volúmenes son mecanismos de persistencia de datos.

Separan la información del ciclo de vida del contenedor.

## Problema

Los contenedores son temporales.

Si se eliminan:

```text
Contenedor eliminado
      ↓
Datos eliminados
```

Esto es inaceptable para:

- Bases de datos.
- Archivos de usuarios.
- Configuraciones.

## Solución

Guardar los datos en un volumen.

```text
Contenedor
      ↓
Volumen
      ↓
Datos
```

El volumen continúa existiendo aunque el contenedor desaparezca.

## Beneficios

- Persistencia.
- Seguridad.
- Reutilización.
- Respaldo.

## Analogía

La casa puede demolerse.

Los muebles se guardan en una bodega.

La bodega es el volumen.

---

# 6. Redes (Networks)

## Concepto

Las redes permiten que los contenedores se comuniquen entre sí.

En aplicaciones modernas es común dividir responsabilidades.

Ejemplo:

```text
Frontend
Backend
Base de Datos
```

Cada componente vive en un contenedor distinto.

Necesitan intercambiar información.

## Función

Docker proporciona redes virtuales para permitir esa comunicación.

## Beneficios

### Descubrimiento de servicios

Los contenedores pueden encontrarse por nombre.

### Aislamiento

Diferentes aplicaciones pueden usar redes separadas.

### Seguridad

Solo los contenedores autorizados pueden comunicarse.

## Analogía

La red es el sistema de carreteras que conecta distintas ciudades.

---

# 7. Variables de Entorno

## Concepto

Son valores configurables que una aplicación recibe al ejecutarse.

Permiten modificar comportamientos sin cambiar el código fuente.

## Problema

Si una aplicación tiene configuraciones fijas:

```text
Servidor = localhost
```

cambiar de entorno resulta complejo.

## Solución

Externalizar la configuración.

```text
DB_HOST
DB_PORT
DB_USER
```

## Ventajas

- Flexibilidad.
- Portabilidad.
- Seguridad.
- Separación entre código y configuración.

## Analogía

Son parámetros que recibe una máquina antes de arrancar.

---

# 8. Docker Compose

## Concepto

Docker Compose permite definir y ejecutar múltiples contenedores mediante un único archivo declarativo.

## Problema

Una aplicación moderna rara vez utiliza un solo contenedor.

Puede requerir:

- Backend
- Frontend
- Base de datos
- Cache

Gestionarlos manualmente es complejo.

## Solución

Definir toda la infraestructura en un archivo.

## Beneficios

### Automatización

Un solo comando levanta todo el entorno.

### Consistencia

Todos los desarrolladores utilizan exactamente la misma configuración.

### Simplicidad

La infraestructura queda documentada.

## Analogía

Es el director de una orquesta que coordina todos los músicos.

---

# 9. Registry

## Concepto

Un registry es un sistema de almacenamiento y distribución de imágenes Docker.

## Función

Actúa como repositorio central.

Permite:

- Compartir imágenes.
- Descargar imágenes.
- Versionar imágenes.
- Distribuir aplicaciones.

## Flujo

```text
Desarrollador
      ↓
Registry
      ↓
Servidor
```

## Analogía

Es una biblioteca donde se almacenan libros listos para ser utilizados.

---

# 10. Docker Hub

## Concepto

Docker Hub es el registry público más utilizado.

Proporciona miles de imágenes listas para usar.

## Funciones

- Almacenamiento.
- Distribución.
- Control de versiones.
- Colaboración.

## Importancia

Reduce enormemente el tiempo de despliegue.

En lugar de construir todo desde cero:

```text
docker pull nginx
```

obtienes una imagen ya preparada.

---

# 11. Docker Engine

## Concepto

Es el núcleo tecnológico de Docker.

Es el componente que realiza el trabajo real.

## Responsabilidades

- Construcción de imágenes.
- Creación de contenedores.
- Gestión de redes.
- Gestión de volúmenes.

## Analogía

Es el motor de un automóvil.

Sin él, el vehículo no se mueve.

---

# 12. Docker Daemon

## Concepto

Es el servicio que ejecuta Docker en segundo plano.

Recibe instrucciones y las transforma en acciones.

## Flujo

```text
Usuario
   ↓
Docker CLI
   ↓
Docker Daemon
   ↓
Docker Engine
```

## Analogía

Es el administrador de una fábrica que recibe órdenes y coordina las operaciones.

---

# 13. Docker CLI

## Concepto

Es la interfaz de línea de comandos utilizada para interactuar con Docker.

## Función

Permite:

- Crear contenedores.
- Construir imágenes.
- Gestionar redes.
- Gestionar volúmenes.

## Analogía

Es el control remoto con el que damos órdenes al sistema.

---

# 14. Bind Mounts

## Concepto

Permiten conectar una carpeta real del sistema anfitrión con un directorio dentro del contenedor.

## Diferencia respecto a Volumes

### Volume

Docker administra el almacenamiento.

### Bind Mount

El usuario controla directamente la ubicación.

## Uso Principal

Desarrollo de software.

Los cambios realizados en archivos locales aparecen inmediatamente dentro del contenedor.

## Analogía

Es una ventana directa entre la computadora y el contenedor.

---

# 15. Layers (Capas)

## Concepto

Las imágenes Docker están construidas mediante capas superpuestas.

Cada instrucción del Dockerfile genera una nueva capa.

## Beneficios

### Reutilización

Capas idénticas pueden compartirse.

### Caché

Docker evita reconstruir capas innecesarias.

### Eficiencia

Reduce almacenamiento y tiempo de construcción.

## Analogía

Construir una imagen es como construir un edificio piso por piso.

Cada piso representa una capa.

---

# 16. Kubernetes

## Concepto

Kubernetes es una plataforma de orquestación de contenedores.

Mientras Docker se enfoca en ejecutar contenedores, Kubernetes se enfoca en administrarlos a gran escala.

## Problema

Administrar cientos o miles de contenedores manualmente es inviable.

## Solución

Automatizar la operación.

## Funciones

- Escalado automático.
- Recuperación ante fallos.
- Balanceo de carga.
- Actualizaciones controladas.
- Gestión de recursos.

## Analogía

Si Docker es un barco, Kubernetes es el sistema que coordina toda una flota de barcos.

---

# Relación General de Todos los Componentes

```text
Dockerfile
     ↓
Construye
     ↓
Imagen
     ↓
Se almacena en
     ↓
Registry
     ↓
Se descarga desde
     ↓
Docker Hub
     ↓
Docker Engine
     ↓
Contenedor
     ↓
Usa Volúmenes
     ↓
Guarda Datos

Contenedor
     ↓
Usa Redes
     ↓
Se comunica con otros Contenedores

Contenedores
     ↓
Docker Compose
     ↓
Aplicación Completa

Muchos Contenedores
     ↓
Kubernetes
     ↓
Orquestación
```