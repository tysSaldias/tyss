# Cómo llega el código a producción

Réplica del sistema que usa RooterValis, adaptada a lo que Tyss tiene de verdad:
SvelteKit + Netlify (allá es Render + Netlify).

## El flujo, en orden

```
rama corta  →  commit  →  push a tu rama  →  PR  →  CI verde  →  Tyto mergea a master  →  Netlify despliega
```

1. **Trabajas en tu rama**, nunca en `master`. Convención: `<agente>/<feature>`
   (`legolas/carrito`, `gimli/texto-nosotros`) o `feat/<feature>` / `fix/<feature>`.
2. **Commiteas en tu rama.** La identidad de git es por worktree: el commit sale
   firmado por el dueño de la casa, no por quien lo pidió.
3. **Abres el PR** contra `master` y esperas el CI.
4. **Tyto decide si mergea.** Nadie más mergea, y nadie pushea a `master`.
5. El merge a `master` dispara el deploy de Netlify.

## Qué verifica el CI

`.github/workflows/ci.yml`, en cada PR y en cada push a `master`:

| paso | comando | estado |
|---|---|---|
| dependencias | `npm ci` | bloqueante |
| tipos | `npm run check` | bloqueante |
| build | `npm run build` | bloqueante |

**W4 — cerrada**: `src/app.d.ts` declara `locals.supabase` como
`SupabaseClient | null`, que es lo que `src/hooks.server.ts` ya hacía cuando faltan
las variables de entorno, y los consumidores (`src/routes/api/reviews/[productId]/`
y `src/routes/producto/[slug]/`) tienen sus guards. El paso de tipos ya no lleva
`continue-on-error`: frena el merge si aparece un error.

En local, `npm run check` todavía puede reportar errores por las variables
`PUBLIC_*` y la de service role ausentes. En CI no aparecen: el workflow las define
como relleno en su bloque `env`.

El número de la deuda lo asigna la **cola de trabajo** de Gandalf
(`~/agentes/gandalf/Tyss/cola.md`), no quien la descubre: es la fuente única de ids.

## El disparador del deploy

Netlify despliega desde **`master`**, por la integración Git del repositorio. La
rama de producción y las variables de entorno viven en el **panel de Netlify**,
no en este repo (no hay site id ni deploy hook en el árbol).

`netlify.toml` solo declara el build (`npm run build`, publica `build`), la versión
de Node y el redirect SSR a `/.netlify/functions/sveltekit-render`.

## Escaneo de secretos antes de commitear

`.githooks/pre-commit` frena dos cosas: archivos de entorno mal nombrados en el
índice (`.env.example` sí está permitido) y credenciales en las líneas agregadas.
Se activa una vez por clon:

```sh
git config core.hooksPath .githooks
```

Si un falso positivo te traba: `SECRET_SCAN_SKIP=1 git commit ...`, y se anota en
el mensaje por qué.

## Migraciones de base

Una a la vez, y **no las corre el deploy**. Los scripts viven en
`supabase/migrations/` y se aplican a mano, por quien tenga el destino.
Son archivos magnéticos: se reclaman en Engram antes de tocarlos.

## Rollback

Revertir el commit en `master` y pushear. Netlify vuelve a desplegar desde ahí.
No hay staging ni previews configurados, así que la verificación post-deploy es
manual: abrir el sitio y revisar la página afectada.

## Lo que falta del lado de GitHub (ajustes de repositorio, no del código)

- **Proteger `master`**: exigir PR y checks verdes antes de mergear.
- **Exigir revisión de CODEOWNERS** (el archivo ya existe, pero la exigencia se
  activa en Settings → Branches).
- **Netlify**: confirmar en el panel que la rama de producción es `master` y que
  las variables de entorno están cargadas.
