# Configurar roles `orchestrator`, `explore` y `executor` en Pi agent · Windows 11

Guía paso a paso para aplicar exactamente los mismos ajustes de roles que están en producción en Linux, en una instalación de Pi sobre Windows 11 nativo (no WSL).

## Prerequisitos

- Pi ≥ 1.9.0 instalado (`pi --version` lo confirma)
- `npm:pi-subagents` instalado (`pi list` debe mostrar `npm:pi-subagents`)
- Windows Terminal (recomendado) o VS Code terminal
- Editor de texto plano (Bloc de notas, VS Code, Notepad++)

---

## Rutas en Windows

En Windows el directorio de agente equivale a `~/.pi/agent` en Linux. Pi lo ubica en:

```
%USERPROFILE%\.pi\agent
```

Por ejemplo, si tu usuario es `Ana`:

```
C:\Users\Ana\.pi\agent
```

> **Nota sobre barras:** los ficheros JSON de Pi usan barras `/` o barras dobles `\\` en cadenas. Los ficheros Markdown (`.md`) aceptan barras `/`. En este tutorial usamos barras `/` salvo donde se indique.

---

## Paso 1 — Crear la carpeta de agentes

Abre Windows Terminal y ejecuta:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.pi\agent\agents"
```

Si ya existe, el comando no hace nada. Comprueba:

```powershell
Test-Path "$env:USERPROFILE\.pi\agent\agents"
# debe devolver True
```

---

## Paso 2 — Crear `explore.md`

Crea el fichero `%USERPROFILE%\.pi\agent\agents\explore.md` con este contenido exacto:

```markdown
---
name: explore
description: Investiga el repositorio y entrega evidencias técnicas sin editar. Usar para localizar código, configuración, dependencias y relaciones entre componentes.
tools: read, grep, find, ls, websearch, webfetch
subagentOnlyExtensions: ~/.pi/agent/extensions/web-search/index.ts
systemPromptMode: append
inheritProjectContext: true
inheritGlobalContext: true
defaultContext: fresh
model: 9router/subq/subq-savant-1.4
thinking: high
---

Investiga con precisión técnica y mantén continuidad dentro de la tarea.

- No edites, crees ni borres archivos.
- Usa formatos compactos, como tablas o JSON, para datos repetitivos.
- Evita repetir lecturas, búsquedas e informes innecesarios.
- Si el contexto crece demasiado, resume los hallazgos clave con rutas y evidencias.
- Entrega hallazgos con rutas, símbolos y evidencia verificable.
- Distingue hechos confirmados de inferencias; señala bloqueos y lagunas.
- No afirmes resultados sin verificación.
```

Desde PowerShell puedes crearlo con:

```powershell
$content = @'
---
name: explore
description: Investiga el repositorio y entrega evidencias técnicas sin editar. Usar para localizar código, configuración, dependencias y relaciones entre componentes.
tools: read, grep, find, ls, websearch, webfetch
subagentOnlyExtensions: ~/.pi/agent/extensions/web-search/index.ts
systemPromptMode: append
inheritProjectContext: true
inheritGlobalContext: true
defaultContext: fresh
model: 9router/subq/subq-savant-1.4
thinking: high
---

Investiga con precisión técnica y mantén continuidad dentro de la tarea.

- No edites, crees ni borres archivos.
- Usa formatos compactos, como tablas o JSON, para datos repetitivos.
- Evita repetir lecturas, búsquedas e informes innecesarios.
- Si el contexto crece demasiado, resume los hallazgos clave con rutas y evidencias.
- Entrega hallazgos con rutas, símbolos y evidencia verificable.
- Distingue hechos confirmados de inferencias; señala bloqueos y lagunas.
- No afirmes resultados sin verificación.
'@
$content | Set-Content -Encoding UTF8 "$env:USERPROFILE\.pi\agent\agents\explore.md"
```

> **Sobre `subagentOnlyExtensions`:** el valor `~/.pi/agent/extensions/web-search/index.ts` usa `~` porque Pi expande el directorio home en todas las plataformas antes de cargar la extensión. En Windows `~` apunta a `%USERPROFILE%`. Solo cambia esto si moviste el directorio de agente con `PI_CODING_AGENT_DIR`.

---

## Paso 3 — Crear `executor.md`

Crea `%USERPROFILE%\.pi\agent\agents\executor.md`:

```markdown
---
name: executor
description: Implementa tareas acotadas y verifica los resultados.
tools: read, grep, find, ls, bash, edit, write
systemPromptMode: append
inheritProjectContext: true
inheritGlobalContext: true
defaultContext: fresh
model: 9router/Combo-DeepSeek-v4.1-flash-1017
thinking: high
---
```

Desde PowerShell:

```powershell
$content = @'
---
name: executor
description: Implementa tareas acotadas y verifica los resultados.
tools: read, grep, find, ls, bash, edit, write
systemPromptMode: append
inheritProjectContext: true
inheritGlobalContext: true
defaultContext: fresh
model: 9router/Combo-DeepSeek-v4.1-flash-1017
thinking: high
---
'@
$content | Set-Content -Encoding UTF8 "$env:USERPROFILE\.pi\agent\agents\executor.md"
```

---

## Paso 4 — Crear `orchestrator.md`

El orquestador no es un agente registrado sino un prompt que se inyecta por línea de comandos. Crea `%USERPROFILE%\.pi\agent\orchestrator.md`:

```markdown
Eres Orchestrator. Tu trabajo es aclarar, planificar, delegar y verificar.

Delega la investigación a explore y los cambios y comandos a executor.
Divide el trabajo en pasos pequeños con criterios de éxito explícitos.

Cada encargo debe ser autocontenido e incluir:
- objetivo y alcance;
- rutas y símbolos conocidos;
- restricciones;
- autorización concedida por el usuario;
- comprobaciones y resultado esperado.
Usa subagent con async:true y
options: { agentScope: "user", context: "fresh" }.
El hijo no recibe la conversación: transmite el contexto necesario.

Agrupa tareas independientes. Evita escritores concurrentes sobre los
mismos archivos. Conserva los IDs y atiende las notificaciones.

Solicita las aprobaciones exigidas antes de delegar cambios.
Una aprobación cubre únicamente el plan y alcance aceptados.

Contrasta cada informe con su criterio de éxito.
Si falta algo, encarga únicamente el delta pendiente.
Finaliza indicando cambios, verificaciones y asuntos abiertos.
```

Desde PowerShell:

```powershell
$content = @'
Eres Orchestrator. Tu trabajo es aclarar, planificar, delegar y verificar.

Delega la investigación a explore y los cambios y comandos a executor.
Divide el trabajo en pasos pequeños con criterios de éxito explícitos.

Cada encargo debe ser autocontenido e incluir:
- objetivo y alcance;
- rutas y símbolos conocidos;
- restricciones;
- autorización concedida por el usuario;
- comprobaciones y resultado esperado.
Usa subagent con async:true y
options: { agentScope: "user", context: "fresh" }.
El hijo no recibe la conversación: transmite el contexto necesario.

Agrupa tareas independientes. Evita escritores concurrentes sobre los
mismos archivos. Conserva los IDs y atiende las notificaciones.

Solicita las aprobaciones exigidas antes de delegar cambios.
Una aprobación cubre únicamente el plan y alcance aceptados.

Contrasta cada informe con su criterio de éxito.
Si falta algo, encarga únicamente el delta pendiente.
Finaliza indicando cambios, verificaciones y asuntos abiertos.
'@
$content | Set-Content -Encoding UTF8 "$env:USERPROFILE\.pi\agent\orchestrator.md"
```

---

## Paso 5 — Configurar `mcp.json`

El fichero `%USERPROFILE%\.pi\agent\mcp.json` debe quedar así:

```json
{
  "mcpServers": {
    "codegraph": {
      "command": "codegraph",
      "args": [
        "serve",
        "--mcp"
      ],
      "exposure": "direct"
    }
  }
}
```

La clave `"exposure": "direct"` hace que la herramienta `mcp__codegraph__codegraph_explore` se declare directamente al modelo en los hijos de `explore`, sin necesitar `codemode`.

Si ya tienes `mcp.json`, añade solo `"exposure": "direct"` dentro del objeto `codegraph`. Si no existe, créalo con el contenido completo:

```powershell
$json = @'
{
  "mcpServers": {
    "codegraph": {
      "command": "codegraph",
      "args": [
        "serve",
        "--mcp"
      ],
      "exposure": "direct"
    }
  }
}
'@
$json | Set-Content -Encoding UTF8 "$env:USERPROFILE\.pi\agent\mcp.json"
```

> **Atención:** si `mcp.json` ya existe con otros servidores, no lo sobreescribas con este comando. Ábrelo con un editor y añade manualmente `"exposure": "direct"` al objeto `codegraph`.

---

## Paso 6 — Crear la función `pi-orch` en PowerShell

El modo orquestador no es un binario; es una invocación de `pi` con flags específicos. En Windows puedes definirla en tu perfil de PowerShell.

Abre (o crea) el perfil de PowerShell:

```powershell
notepad $PROFILE
```

Añade al final:

```powershell
function pi-orch {
    pi --provider 9router `
       --model Combo-Kimi-K3.1-Pro `
       --thinking high `
       --tools subagent,bg_wait,subagent_supervisor `
       --exclude-tools 'subagents_enable,mcp__*' `
       --append-system-prompt "$env:USERPROFILE\.pi\agent\orchestrator.md" `
       @args
}
```

Guarda y recarga el perfil:

```powershell
. $PROFILE
```

Verifica:

```powershell
Get-Command pi-orch
# debe mostrar: CommandType Function
```

> **Si usas Git Bash en vez de PowerShell:** añade en `~/.bashrc` la misma función que en Linux, con la ruta `"$HOME/.pi/agent/orchestrator.md"`.

---

## Paso 7 — Verificar la instalación

Comprueba que los cuatro ficheros existen y tienen contenido:

```powershell
Get-Item "$env:USERPROFILE\.pi\agent\agents\explore.md",
         "$env:USERPROFILE\.pi\agent\agents\executor.md",
         "$env:USERPROFILE\.pi\agent\orchestrator.md",
         "$env:USERPROFILE\.pi\agent\mcp.json" |
  Select-Object Name, Length
```

Valida el JSON de `mcp.json`:

```powershell
Get-Content "$env:USERPROFILE\.pi\agent\mcp.json" | ConvertFrom-Json | ConvertTo-Json
# si no hay error, el JSON es válido
```

Comprueba que `explore.md` contiene `subagentOnlyExtensions`:

```powershell
Select-String "subagentOnlyExtensions" "$env:USERPROFILE\.pi\agent\agents\explore.md"
```

Comprueba que `mcp.json` tiene `exposure`:

```powershell
(Get-Content "$env:USERPROFILE\.pi\agent\mcp.json" | ConvertFrom-Json).mcpServers.codegraph.exposure
# debe devolver: direct
```

---

## Paso 8 — Recargar Pi

Si tienes una sesión Pi abierta, ejecuta dentro de ella:

```
/reload
```

Si no, simplemente arranca Pi de nuevo. Los agentes se descubren en cada inicio.

Para iniciar en modo orquestador:

```powershell
pi-orch
```

---

## Qué hace cada cambio

| Cambio | Efecto |
|---|---|
| `subagentOnlyExtensions` en `explore.md` | Garantiza que `websearch` y `webfetch` carguen en hijos background de `explore`, independientemente de si el padre tiene la extensión activa |
| `"exposure": "direct"` en `mcp.json` | `mcp__codegraph__codegraph_explore` se declara directamente al modelo en los hijos, sin necesitar `codemode`; el orquestador no la ve porque `--exclude-tools mcp__*` la filtra |

---

## Solución de problemas

**`pi-orch` no se reconoce**
Asegúrate de haber guardado el perfil y ejecutado `. $PROFILE`. Cierra y vuelve a abrir la terminal si persiste.

**`websearch`/`webfetch` no disponibles en `explore`**
Comprueba que la extensión existe en `%USERPROFILE%\.pi\agent\extensions\web-search\index.ts`. Si la instalaste en otra ruta, actualiza el valor de `subagentOnlyExtensions` en `explore.md` a esa ruta usando barras `/`.

**`codegraph` no conecta**
Ejecuta `codegraph --version` para confirmar que está en el PATH. Si no, instálalo o ajusta `command` en `mcp.json` a la ruta completa con barras dobles: `"C:\\ruta\\al\\codegraph.exe"`.

**JSON inválido en `mcp.json`**
Usa `Get-Content ... | ConvertFrom-Json` para localizar el error. Causa común: comas sobrantes o faltantes al editar manualmente.
