# Git Cheatsheet

Proyecto personal para registrar comandos y flujos de Git mientras practico en la terminal.

## Comandos básicos aprendidos

| Comando | Para qué sirve |
|---|---|
| `git init` | Inicializa un repositorio Git en la carpeta actual |
| `git status` | Muestra el estado de los archivos |
| `git add archivo` | Prepara un archivo para hacer commit |
| `git commit -m "mensaje"` | Registra cambios en el historial |
| `git log --oneline` | Muestra el historial en formato resumido |

## Flujo básico

1. Crear o modificar archivos.
2. Revisar estado con `git status`.
3. Preparar cambios con `git add`.
4. Confirmar cambios con `git commit`.
5. Revisar historial con `git log`.

| `git diff` | Muestra los cambios que aún no preparaste con `git add` |
Y un tip extra: si alguna vez querés que Git no use el visor y muestre todo de una, podés escribir:
1 git --no-pager diff


| `git diff` | Muestra cambios pendientes (antes del add) |
| `git restore <archivo>` | Descarta cambios no commiteados |
| `git log --oneline` | Historial resumido, una línea por commit |
| `git --no-pager diff` | Muestra el diff sin abrir el visor |

| `git add .` | Prepara todos los cambios (revisar status antes) |
| `git commit -a -m "..."` | add + commit en un paso (solo archivos rastreados) |

## Convenciones de nombres

- `README.md` va en mayúsculas por convención universal.
- Otros nombres especiales: `LICENSE`, `Makefile`, `Dockerfile`.
- Mis archivos y carpetas propios: siempre minúsculas.
