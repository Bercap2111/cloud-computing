# Ciclo de Vida de un Contenedor Docker

## Introducción

Un contenedor no existe para siempre. Desde que se crea hasta que se elimina, pasa por varios estados que conforman su ciclo de vida.

Comprender este ciclo es fundamental porque permite administrar correctamente aplicaciones, recursos y datos.

---

# Visión General

```text
Imagen
   ↓
Creación
   ↓
Creado (Created)
   ↓
Inicio
   ↓
Ejecución (Running)
   ↓
Detención
   ↓
Detenido (Stopped)
   ↓
Reinicio (Opcional)
   ↓
Ejecución (Running)
   ↓
Eliminación
   ↓
Eliminado (Removed)
```

---

# 1. Imagen Disponible

## ¿Qué ocurre?

Antes de crear un contenedor debe existir una imagen.

La imagen contiene:

- Sistema operativo base.
- Dependencias.
- Configuración.
- Aplicación.

## Ejemplo

```bash
docker pull nginx
```

Resultado:

```text
Imagen nginx disponible localmente
```

## Conceptualmente

La imagen es el plano de construcción.

Todavía no existe ningún contenedor.

---

# 2. Creación del Contenedor (Created)

## ¿Qué ocurre?

Docker utiliza una imagen para crear un contenedor.

En este punto:

- El contenedor existe.
- Tiene sistema de archivos propio.
- Tiene configuración propia.
- Todavía NO está ejecutándose.

## Ejemplo

```bash
docker create nginx
```

Estado:

```text
Created
```

## Conceptualmente

Es como construir una casa.

La casa ya existe físicamente, pero nadie vive en ella todavía.

---

# 3. Inicio del Contenedor (Starting)

## ¿Qué ocurre?

Docker prepara el entorno para ejecutar la aplicación.

Realiza tareas como:

- Asignar memoria.
- Configurar red.
- Configurar volúmenes.
- Inicializar procesos.

Este estado suele durar muy poco tiempo.

## Conceptualmente

Es el momento en que una computadora está arrancando.

Todavía no está lista para ser utilizada.

---

# 4. Ejecución (Running)

## ¿Qué ocurre?

La aplicación principal del contenedor está funcionando.

Estado:

```text
Running
```

## Ejemplo

```bash
docker start nginx
```

o

```bash
docker run nginx
```

## Características

Durante este estado:

- Consume CPU.
- Consume memoria.
- Puede recibir solicitudes.
- Puede comunicarse con otros contenedores.
- Puede escribir datos en volúmenes.

## Conceptualmente

La casa ya está habitada.

La aplicación está realizando trabajo.

---

# 5. Pausa (Paused)

## ¿Qué ocurre?

Docker puede congelar temporalmente los procesos del contenedor.

## Ejemplo

```bash
docker pause nginx
```

Estado:

```text
Paused
```

## Características

- El contenedor sigue existiendo.
- Conserva memoria.
- No ejecuta procesos.
- No realiza trabajo.

## Reanudar

```bash
docker unpause nginx
```

## Conceptualmente

Es como poner una película en pausa.

No se pierde el progreso.

Simplemente se detiene temporalmente.

---

# 6. Detención (Stopped)

## ¿Qué ocurre?

La aplicación principal deja de ejecutarse.

## Ejemplo

```bash
docker stop nginx
```

Estado:

```text
Exited
```

o

```text
Stopped
```

## Características

- El contenedor sigue existiendo.
- Los procesos ya no se ejecutan.
- No consume CPU.
- Conserva configuración.

## Conceptualmente

La casa sigue construida.

Simplemente ya no hay nadie viviendo en ella.

---

# 7. Reinicio (Restart)

## ¿Qué ocurre?

Un contenedor detenido puede volver a ejecutarse.

## Ejemplo

```bash
docker restart nginx
```

o

```bash
docker start nginx
```

## Flujo

```text
Stopped
    ↓
Running
```

## Conceptualmente

Es volver a abrir un programa que habías cerrado.

---

# 8. Eliminación (Removed)

## ¿Qué ocurre?

Docker elimina completamente el contenedor.

## Ejemplo

```bash
docker rm nginx
```

Estado:

```text
Removed
```

## Consecuencias

Se elimina:

- Configuración interna.
- Sistema de archivos del contenedor.
- Historial del contenedor.

No se elimina:

- La imagen original.
- Los volúmenes asociados (si son externos).

## Conceptualmente

La casa es demolida.

Ya no existe.

---

# Estados Reales de Docker

## Created

```text
Contenedor creado
No ejecutándose
```

---

## Running

```text
Contenedor ejecutándose
```

---

## Paused

```text
Contenedor congelado temporalmente
```

---

## Exited

```text
Contenedor detenido
```

---

## Removed

```text
Contenedor eliminado
```

---

# Relación con los Volúmenes

Un punto importante es que los volúmenes tienen un ciclo de vida independiente.

## Ejemplo

```text
Contenedor
    ↓
Volumen
```

Si eliminas el contenedor:

```text
Contenedor ❌
Volumen ✅
```

Los datos continúan existiendo.

Esto permite recrear contenedores sin perder información.

---

# Relación con la Imagen

La imagen normalmente sobrevive al contenedor.

```text
Imagen
   ↓
Contenedor A

Imagen
   ↓
Contenedor B

Imagen
   ↓
Contenedor C
```

Una misma imagen puede generar múltiples contenedores a lo largo del tiempo.

---

# Ciclo de Vida Completo

```text
1. Descargar Imagen
        ↓
2. Crear Contenedor
        ↓
3. Iniciar Contenedor
        ↓
4. Running
        ↓
5. Pause (Opcional)
        ↓
6. Running
        ↓
7. Stop
        ↓
8. Restart (Opcional)
        ↓
9. Running
        ↓
10. Remove
```

---

# Resumen

| Estado | Descripción |
|----------|-------------|
| Image | Plantilla disponible |
| Created | Contenedor creado pero no iniciado |
| Running | Aplicación ejecutándose |
| Paused | Ejecución congelada temporalmente |
| Stopped / Exited | Aplicación detenida |
| Restarted | Contenedor reiniciado |
| Removed | Contenedor eliminado |

## Idea Fundamental

Un contenedor es un recurso temporal:

```text
Imagen
   ↓
Crear
   ↓
Ejecutar
   ↓
Detener
   ↓
Eliminar
```

Los datos importantes no deben vivir dentro del contenedor, sino en volúmenes, ya que los contenedores están diseñados para ser creados y destruidos continuamente.
