---
name: pr-evidence
description: Genera y adjunta al PR la evidencia de que un cambio funciona (tests, capturas y videos con Playwright, peticiones HTTP con su respuesta) en los repos de UNI2-Microcredito. La evidencia debe ser real (salida literal de comandos, capturas, videos, respuestas), nunca una afirmación; si algo no se pudo probar, se declara explícitamente en el PR. Úsala cuando vayas a crear un PR, cuando digan "listo para PR", "adjuntar evidencia", "probar este cambio" o "/pr-evidence", y siempre antes de `gh pr create`. No la uses para commits, para crear issues ni para cambios sin efecto en el comportamiento (solo documentación o comentarios).
---

# pr-evidence

## Objetivo
Generar la evidencia verificable de que un cambio funciona, antes de crear
el PR. La evidencia debe ser real (salida literal de comandos, capturas,
videos, respuestas), nunca una afirmación. Si algo no se pudo probar, se
declara explícitamente.

## Carpeta de evidencia
Crea `evidencia-<número-de-issue>/` en el escritorio del usuario, con las
subcarpetas que apliquen al cambio:

```
evidencia-<número-de-issue>/
├── backend/
│   ├── <nombre>.postman_collection.json
│   ├── ejecucion.txt
│   ├── capturas/
│   └── archivos-generados/
├── frontend/
└── LEEME.md
```

El número sale del issue vinculado al PR (rama, descripción o argumento
del usuario). Si no se puede determinar, pregúntalo, no lo inventes.

Si algo no se pudo probar, dilo en `LEEME.md` en la raíz: qué falta y por qué.

## Backend: cambios de API

### Entregable 1: colección de Postman
- Guarda `backend/<nombre>.postman_collection.json`.
- Un request por cada endpoint nuevo o modificado, con casos de éxito y
  de error relevantes.
- Cada request lleva tests (assertions) que definen "funciona como se
  espera": status, estructura de la respuesta, valores clave.
- Variables de entorno para URLs y credenciales. Nunca tokens,
  contraseñas ni datos reales dentro del archivo.

### Entregable 2: ejecución y capturas
- Ejecuta la colección contra el ambiente de pruebas, nunca producción.
- Guarda una captura por cada request en `backend/capturas/`.
- Guarda la salida literal de la ejecución en `backend/ejecucion.txt`.

### Plantilla de captura por request
Cada captura debe mostrar, en una sola imagen y sin recortes:
1. Método y URL completa (con el ambiente visible: staging, QA, etc.).
2. Body enviado, si lo hay, y los headers relevantes.
3. Status code y tiempo de respuesta.
4. Body de la respuesta completo (si es muy largo, la parte relevante y
   una nota de que se recortó).
5. Resultado de los tests: cada assertion con su estado (pass/fail).

Reglas:
- Oculta o enmascara tokens, contraseñas, cédulas y cualquier dato
  personal real antes de guardar la captura.
- Nombre: `NN-<accion>-<resultado>.png`, por ejemplo
  `03-crear-cliente-exito.png` o `04-crear-cliente-sin-nombre-400.png`.
- Los casos de error esperados también llevan captura.
- Si un request falla, no lo omitas: captúralo y anótalo en `LEEME.md`.

### Archivos generados
Si el cambio genera un archivo (plano, Excel, CSV, PDF, etc.), una muestra
va en `backend/archivos-generados/`.

## Frontend: cambios de interfaz
(Pendiente de definir: capturas y videos con Playwright.)
