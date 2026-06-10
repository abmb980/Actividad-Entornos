# Recuperación Entornos de Desarrollo - Git

## Datos del proyecto

Nombre del proyecto: recuperacion-entornos-git

Autor: [Tu nombre]

Fecha: [Fecha de entrega]

---

# Objetivo

El objetivo de esta práctica ha sido utilizar Git para gestionar el control de versiones de un documento XML, trabajando con ramas, commits, fusiones y resolución de conflictos.

---

# Estructura del proyecto

```
recuperacion-entornos-git
│
├── documentacion
│
├── xml
│   └── catalogo.xml
│
└── README.md
```

---

# Archivo XML inicial

Se creó un archivo XML llamado `catalogo.xml` que representa un catálogo de libros.

Libros iniciales:

1. El nombre del viento
2. Fundación

Cada libro contiene:

- id
- título
- autor
- categoría
- precio

---

# Ramas creadas

## Rama principal

- master

## Rama libros

En esta rama se realizaron los siguientes cambios:

### Commit 1

Se añadieron dos nuevos libros:

- Dune
- 1984

### Commit 2

Se modificó la categoría del libro:

- El nombre del viento

Cambio realizado:

- Fantasía → Fantasía Épica

### Commit 3

Se modificó el título del libro:

- El nombre del viento
- El nombre del viento - Saga crónica

---

## Rama precios

En esta rama se realizaron los siguientes cambios:

### Commit 1

Se modificaron los precios de:

- El nombre del viento
- Fundación

Cambios:

- 20.00 → 25.00
- 15.00 → 17.00

### Commit 2

Se modificó el título del libro:

- El nombre del viento
- El nombre del viento - Edición Especial

---

# Conflicto generado

El conflicto se produjo durante la fusión de las ramas `libros` y `precios`.

La causa fue que ambas ramas modificaron el mismo elemento del archivo XML:

```xml
<titulo>El nombre del viento</titulo>
```

Cada rama realizó una modificación diferente sobre el mismo contenido.

Git detectó el conflicto durante el comando:

```bash
git merge precios
```

Mostrando marcas de conflicto en el archivo `catalogo.xml`.

---

# Resolución del conflicto

El conflicto se resolvió manualmente editando el archivo `catalogo.xml`.

Se eliminaron las marcas:

```text
<<<<<<< HEAD
=======
>>>>>>> precios
```

Se conservaron los cambios más relevantes de ambas ramas:

```xml
<titulo>El nombre del viento - Edicion Especial</titulo>
<autor>Patrick Rothfuss</autor>
<categoria>Fantasia Epica</categoria>
<precio>25.00</precio>
```

Después se ejecutaron los comandos:

```bash
git add .
git commit -m "Conflicto resuelto entre ramas libros y precios"
```

---

# Comandos Git utilizados

Inicialización del repositorio:

```bash
git init
```

Comprobación del estado:

```bash
git status
```

Añadir archivos:

```bash
git add .
```

Crear commits:

```bash
git commit -m "mensaje"
```

Crear ramas:

```bash
git checkout -b libros
git checkout -b precios
```

Cambiar de rama:

```bash
git checkout master
git checkout libros
git checkout precios
```

Fusionar ramas:

```bash
git merge libros
git merge precios
```

Consultar historial:

```bash
git log --oneline --graph --all
```

Consultar ramas:

```bash
git branch
```

---

# Dificultades encontradas

La principal dificultad fue la generación y resolución del conflicto durante la fusión de ramas.

Fue necesario identificar las diferencias entre ambas versiones del archivo XML y decidir qué cambios conservar.

También fue importante eliminar correctamente las marcas de conflicto para que el XML siguiera siendo válido.

---

# Resultado final

El proyecto cumple los requisitos establecidos:

- Repositorio Git creado correctamente.
- Archivo XML válido y bien estructurado.
- Más de 6 commits realizados.
- Dos ramas adicionales a la principal.
- Conflicto generado y resuelto correctamente.
- README explicativo completado.
- Evidencias mediante capturas de pantalla.

---

# Reflexión personal

Esta práctica me ha permitido comprender el funcionamiento básico de Git y la gestión de versiones mediante ramas. He aprendido a crear commits significativos, trabajar en diferentes ramas de desarrollo, fusionar cambios y resolver conflictos de manera manual. Estos conocimientos son fundamentales para el trabajo colaborativo en proyectos de desarrollo de software.