# Comparador SQL

Compara scripts SQL y genera un reporte de diferencias.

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
