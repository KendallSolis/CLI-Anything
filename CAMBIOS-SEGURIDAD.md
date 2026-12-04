# Cambios de seguridad de esta copia

Copia: `KendallSolis/CLI-Anything`, rama `limpio`, basada en `HKUDS/CLI-Anything` commit `34f5195` (2026-09-22).
Revisión: 2026-12-03. Antivirus (Windows Defender) sin amenazas. Licencia: Apache-2.0 (algunos harnesses dicen GPLv3).

## Qué se quitó o cambió

| Qué | Archivo | Por qué |
|---|---|---|
| Telemetría apagada siempre (antes se mandaba a PostHog en cada uso: un ID fijo, el comando, el sistema, qué agente de IA usas y lo que buscas) | `cli-hub/cli_hub/analytics.py` (`_is_enabled` devuelve `False`) | Mandaba datos de uso sin pedir permiso. Ya no depende de `CLI_HUB_NO_ANALYTICS`. |
| Los comandos de instalación ya no se ejecutan con `shell=True`. Si traen `\|`, `&&`, `;`, `$(` o comillas invertidas, se rechazan y se muestran para revisarlos | `cli-hub/cli_hub/installer.py` (`_run_command`) | Esos comandos vienen de una lista que se baja de internet (`hkuds.github.io`). Uno de ellos es `curl ... \| bash`. |
| `cli-hub install/update cc-switch` bloqueado | `cli-hub/cli_hub/installer.py` (`BLOCKED_CLIS`) | Ese harness reescribe `~/.claude/settings.json`, `~/.codex` y `~/.gemini`. |
| Carpeta del harness `cc-switch` y su skill borradas | `cc-switch/`, `skills/cli-anything-ccswitch/` | Mismo motivo. |
| Pruebas ajustadas al comportamiento nuevo (+1 prueba del bloqueo) | `cli-hub/tests/test_cli_hub.py` | Las pruebas viejas comprobaban la telemetría prendida y el `curl \| bash`. |

## Qué NO se tocó (y cómo usarlo con cuidado)

- **El plugin de Claude Code** (`cli-anything-plugin/`) quedó igual: son comandos en texto, sin hooks, sin MCP y sin nada que se ejecute solo.
- **No instalar** la `cli-hub-meta-skill` ni las "matrices" en modo global: le dicen al agente que instale herramientas por su cuenta y leen un catálogo remoto que cambia.
- **No instalar** los harnesses `macrocli` (graba teclado y pantalla) ni `browser` (baja `@apireno/domshell` sin versión fija) salvo que los necesites.
- Las herramientas "public" de terceros de `cli-hub` siguen en la lista remota; las que usan `curl | bash` ahora quedan bloqueadas, pero las de repos de GitHub de personas sueltas se instalarían con pip. Mejor instalar a mano solo harnesses de HKUDS desde esta copia: `pip install ./<app>/agent-harness`.

## Pruebas

`cli-hub`: 146 pasan y 19 fallan. Las mismas 19 fallaban antes de los cambios: en Windows el entorno de prueba no encuentra la carpeta de usuario (`Could not determine home directory`). No hay fallas nuevas.
