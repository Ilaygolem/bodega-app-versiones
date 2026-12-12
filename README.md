# Bodega Log: versiones

Este repositorio solo guarda el **instalador de Windows de la última versión** de
Bodega Log y el archivo `latest.json` que la app consulta al abrirse para saber
si hay una versión nueva. No contiene código fuente ni datos.

- Lo actualiza solo la compilación de cada versión: no se edita a mano.
- Cada instalador va **firmado**; la app rechaza cualquier archivo que no traiga
  la firma correcta, aunque venga de este mismo lugar.
- Se guarda solo la última versión (cada publicación reemplaza a la anterior).
