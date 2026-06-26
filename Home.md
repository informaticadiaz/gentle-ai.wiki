Welcome to the gentle-ai wiki!
perdon por ser ia dependiente

este error lo tengo en arch cuando intento ejecutar gentle-ai

❯ opencode-plugin:sdd-engram-plugin
    ✗ community-tool:codegraph
    ✓ component:claude-theme
    ✓ component:context7
    ✓ component:persona
    ✓ component:engram
    ✓ component:gga
    ✓ component:opencode-gentle-logo
    ✓ component:permissions
    ✓ component:sdd
    ✓ component:skills
    · apply:rollback-restore

  Logs
    FAILED: community-tool:codegraph — install community tool "codegraph": run "npm install -g
    output:
    npm error code EACCES
    npm error syscall mkdir
    npm error path /usr/lib/node_modules/@colbymchenry
    npm error errno -13
    npm error Error: EACCES: permission denied, mkdir '/usr/lib/node_modules/@colbymchenry'
    npm error     at async mkdir (node:internal/fs/promises:1501:10)
    npm error     at async /usr/lib/node_modules/npm/node_modules/@npmcli/arborist/lib/arborist
    npm error     at async Promise.allSettled (index 0)
    npm error     at async #reifyPackages (/usr/lib/node_modules/npm/node_modules/@npmcli/arbor
    npm error     at async Arbor(/usr/lib/node_modules/npm/node_modules/@npmcli/arbor
    npm error     at async Insta
  (/usr/lib/node_modules/npm/lib
    npm error     at async Npm.em/lib/npm.js:193:9)
    npm error     at async modulles/npm/lib/cli/entry.js:67:5)
  {
    npm error   errno: -13,
    npm error   code: 'EACCES',
    npm error   syscall: 'mkdir'  npm error   path: '/usr/lib/  npm error }  npm error  npm error The operation was stem.  npm error It is likely you d access this file as thecurrent u
    npm error
    npm error If you believe thie, please double-check the
  permiss
    npm error A complete log of this run can be found in:
  /home/ignacio/.npm/_logs/2026-
    pipeline completed with errors

  Listed 1 directory, called plul command

The npm global prefix is /usr s. Global packages are trying to
write to /usr/lib/node_modules

The clean fix is to point npm's prefix to a user-owned directory:

  Searched for 1 pattern

You're using the system node (sr — global installs need root.
Two options:

Option A — configure npm to use a user prefix (recommended):

mkdir -p ~/.npm-global
npm config set prefix '~/.npm-

Then add to your ~/.config/fis
fish_add_path ~/.npm-global/bi

After that, re-run the codegra

Option B — install node via Li

brew install node

Brew installs node to a user-oalls work without any prefixhacks.

Which do you prefer?

utilice la opcion A y pude instalar gentle-ai en arch, no se si aporta valor, o si se puede revisar una solucion sobre este problema particular que ocurrio al momento de instalar gentle-ai en mi arch linux