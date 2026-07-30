# repository

El catálogo público de Agent Kits: recursos instalables con la CLI
[`agent-kits`](https://github.com/LuchoC-Dev/agent-kits).

## Cómo se usa

```powershell
agent-kits source add public https://github.com/LuchoC-Dev/repository.git
agent-kits source sync public
agent-kits search
agent-kits install <nombre> --project . --yes
```

Cada recurso vive en su propio directorio con un `agent-kit.json` que declara su identidad
—un UUID estable—, su nombre de instalación, su versión y sus dependencias. La referencia
completa del formato está en
[`docs/cli.md`](https://github.com/LuchoC-Dev/agent-kits/blob/main/docs/cli.md).

## Cómo llega el contenido acá

**Este repositorio es un espejo publicado.** No se edita a mano: su contenido llega
únicamente por pull request desde el catálogo de origen, que es privado.

```text
repository-private  ──publicación──▶  repository
```

Nada nace público. Un recurso se crea en el origen y sólo aparece acá cuando alguien decide
publicarlo explícitamente, con un pull request que enumera todo lo que la publicación
arrastra —incluidas las dependencias que se vuelven públicas con él— para que aprobarlo sea
una decisión informada.

La rama `main` está protegida: no se puede empujar directo, ni siquiera con un token de
administrador. Todo pasa por un pull request.

## Qué no vas a encontrar

Recursos privados. Si un recurso no está acá, no fue publicado, y este repositorio no
revela su existencia.
