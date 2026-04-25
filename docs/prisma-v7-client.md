# Prisma ORM 7 y cliente generado

Este proyecto usa Prisma ORM 7.8.0 con NestJS y SQLite. La configuracion actual del cliente esta en `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}
```

## Que cambia con Prisma 7

En Prisma 7, el flujo recomendado para Prisma Client usa el generador `prisma-client` y requiere definir explicitamente un `output`. Eso significa que el cliente no se debe asumir como una pieza magica dentro de `node_modules`: el codigo del cliente se genera en la ruta configurada por el proyecto.

En este repositorio, esa ruta es:

```txt
generated/prisma
```

Por eso, el servicio de Prisma de NestJS debe importar el cliente desde el archivo generado por el proyecto:

```ts
import { PrismaClient } from '../../generated/prisma/client';
```

No se debe cambiar ese import a `@prisma/client` mientras el `schema.prisma` siga usando `provider = "prisma-client"` con `output = "../generated/prisma"`.

## Por que aparecio el error

El error fue:

```txt
Cannot find module '@prisma/client' or its corresponding type declarations.
```

Ese error puede aparecer por dos causas relacionadas:

1. El paquete `@prisma/client` no esta instalado.
2. El codigo esta intentando importar desde `@prisma/client`, pero el proyecto esta configurado para usar el cliente generado en `generated/prisma`.

En este proyecto se necesitan ambos paquetes:

```txt
prisma          -> CLI y migraciones
@prisma/client  -> runtime usado por el cliente generado
```

Aunque el import de la aplicacion salga desde `generated/prisma/client`, el cliente generado por Prisma sigue dependiendo del runtime de `@prisma/client`.

## Como corregirlo

Si aparece este problema en una instalacion local, ejecutar:

```bash
yarn add @prisma/client
yarn prisma generate
```

Si ya existe `@prisma/client` en `package.json`, normalmente basta con regenerar el cliente:

```bash
yarn prisma generate
```

Despues de cambiar `prisma/schema.prisma`, crear una migracion o modificar modelos, tambien hay que regenerar el cliente para que TypeScript conozca los tipos nuevos:

```bash
yarn prisma generate
```

## Archivos generados y versionamiento

El directorio `generated/prisma` es codigo generado por Prisma. No se edita manualmente.

Si el directorio no existe despues de clonar o instalar el proyecto, hay que generarlo con:

```bash
yarn prisma generate
```

La base SQLite local `dev.db` es un artefacto de desarrollo. Las migraciones que explican la estructura de la base viven en `prisma/migrations` y esas si deben versionarse.

## Referencias

- Prisma Client generation: https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/generating-prisma-client
- Prisma generators reference: https://www.prisma.io/docs/orm/prisma-schema/overview/generators
