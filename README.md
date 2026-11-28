# promethixia-instaladores

Instaladores públicos del POS Promethixia. **El código no está aquí**: solo las releases con los `.exe`.

## Descargas actuales

| Windows | Archivo |
| --- | --- |
| 10 / 11 (64 bits) | [Promethixia-POS-Instalador-1.0.1-Windows10-11.exe](https://github.com/promethix-IA/promethixia-instaladores/releases/download/instalador-1.0.1/Promethixia-POS-Instalador-1.0.1-Windows10-11.exe) |
| 7 / 8 / 8.1 (64 bits) | [Promethixia-POS-Instalador-1.0.1-Windows7-8.exe](https://github.com/promethix-IA/promethixia-instaladores/releases/download/instalador-1.0.1/Promethixia-POS-Instalador-1.0.1-Windows7-8.exe) |

Si el enlace 1.0.1 aún no existe, usa la [última release](https://github.com/promethix-IA/promethixia-instaladores/releases).

## Cómo publicar una versión nueva

1. En [Sistema-Pos-Escritorio](https://github.com/promethix-IA/Sistema-Pos-Escritorio) genera los instaladores (Actions → **Instaladores Windows** → Run workflow).
2. Descarga los artifacts `Promethixia-POS-Windows10-11` y `Promethixia-POS-Windows7-8`.
3. Aquí crea una release con tag `instalador-X.Y.Z` (ej. `instalador-1.0.1`) y sube los dos `.exe`.
4. Actualiza las URLs en `Sistema-Pos-Front/src/lib/download.ts` y `Sistema-Pos-back/app/desktop/installer.py`.
