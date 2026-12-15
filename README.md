# Comparador SQL

Compara scripts SQL y genera un reporte de diferencias.

## Tecnologías relevantes

- **Node.js `>=18`** (CommonJS, `node:fs`, `node:path`) y runner nativo **`node --test`**
- **JavaScript** y **SQL (T-SQL / Intelisis)**
- **Ramda `^0.26.1`**
- **iconv-lite `^0.5.2`** y **chardet `^0.8.0`** (detección y lectura de archivos SQL en distintas codificaciones)
- **Expresiones regulares** para normalización de cláusulas (`WITH (NOLOCK)`, `WITH (ROWLOCK)`) y comparación

## Requisitos

- Node.js 18 o posterior.
- npm.

## Instalación y uso

```bash
git clone https://github.com/luisangeltech/FilesCompare.git
cd FilesCompare
npm install
npm start
```

También puedes ejecutar el comando con su nombre descriptivo:

`npm run comparar:sql`

Los archivos de entrada se encuentran en `src/ComparadorSQL/Testing/`. Los resultados se escriben en `src/ComparadorSQL/output/`; las entradas no se sobrescriben.

## Pruebas

```bash
npm test
```

Las pruebas usan archivos temporales y verifican que los ejemplos de entrada permanezcan intactos.

## Historia

Este repositorio conserva la historia original de **FilesCompare** y ahora incluye una versión ejecutable autónoma. Esta herramienta también forma parte de la [colección HerramientasIntelisis](https://github.com/luisangeltech/HerramientasIntelisis/tree/master/ComparadorSQL).
