# MovistarEPG

Guía XMLTV de Movistar+ en ventanas de 1, 2 y 7 días, con catch-up de 4 y
7 días atrás.

| Fichero | Ventana | Contenido aprox. |
| --- | --- | --- |
| `epg1.xml.gz` | 1 día (hoy) | ~3.300 pases |
| `epg2.xml.gz` | 2 días (hoy + mañana) | ~6.700 pases |
| `epg7.xml.gz` | 7 días (hoy .. +6) | ~24.000 pases |
| `catchup4.xml.gz` | `[hoy-4, hoy+7)` | ~39.000 pases |
| `catchup7.xml.gz` | `[hoy-7, hoy+7)` | ~49.000 pases |

Los cinco se regeneran cada día (04:10) y se publican en este repositorio.
Cada canal lleva el `tvg-id` de la lista M3U como id XMLTV, el nombre como
`display-name` y el logo oficial. Los programas de la API incluyen `<desc>`
con su descripción/sinopsis. Solo se publican canales con programas.
Los `.xml` sin comprimir no se publican.

## Consumo

```
#EXTM3U url-tvg="https://raw.githubusercontent.com/mateodd1/MovistarEPG/main/epg7.xml.gz"
```

Para catch-up usa `catchup7.xml.gz` (cubre 7 días atrás y los 7 de directo)
o `catchup4.xml.gz` (4 días atrás y 7 de directo).

El generador es privado; este repositorio solo contiene los datos.
