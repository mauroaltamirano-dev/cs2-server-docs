# Comandos del servidor de entrenamiento CS2

Esta guía reúne los comandos generales para conectarse, cambiar el modo del servidor y usar los plugins de entrenamiento. Los datos entre `<...>` los proporciona un administrador. Para partidos y scrims, consultar [Comandos de scrims](COMANDOS_SCRIMS.md).

## Entrar y empezar a entrenar

Configurar la contraseña y conectarse con IP desde la consola de CS2:

```text
password tuki26
connect 190.17.107.4:27015
```

## Dónde se escribe cada comando

| Lugar | Uso |
| --- | --- |
| **Chat del juego (chat equipo o todos)** | Usar los plugins con comandos que empiezan por `!` o `.`. |

## Comandos globales de TukiServerCore 2.0.0

Estos comandos están desplegados y se escriben en el **chat**.

### Cambiar el modo del servidor

| Comando | Para qué sirve | Permiso |
| --- | --- | --- |
| `!default` | Vuelve al modo normal y desactiva los plugins de entrenamiento. | `@tukiservercore/use` o permiso heredado de ModeRouter |
| `!matchzy` | Reinicia el mapa y carga MatchZy para partidos o scrims. | `@tukiservercore/use` o permiso heredado de ModeRouter |
| `!rounds` | Reinicia el mapa y carga Practice Rounds. | `@tukiservercore/use` o permiso heredado de ModeRouter |
| `!prefire` | Si Prefire está inactivo, reinicia el mapa y lo carga. Si ya está activo, abre el menú de OpenPrefirePrac. | `@tukiservercore/use` o permiso heredado de ModeRouter |

`!modo ...` no está disponible. TukiServerCore tampoco registra `!prac`: MatchZy puede usar ese comando dentro de su propio flujo de práctica.

Los comandos completos de MatchZy están en [Comandos de scrims](COMANDOS_SCRIMS.md).

### Moderación

| Comando | Para qué sirve | Permiso |
| --- | --- | --- |
| `!players` | Lista los jugadores conectados y sus SteamID64. | Público |
| `!kick <steamid64> <motivo>` | Expulsa a un jugador. | `@css/kick` |
| `!slay <steamid64>` | Mata al jugador indicado. | `@css/slay` |
| `!pban <steamid64> <minutos\|perm> <motivo>` | Aplica un ban persistente por minutos o de forma permanente. | `@css/ban` |
| `!unban <steamid64>` | Elimina un ban persistente. | `@css/unban` |

TukiServerCore no registra `!ban` de forma deliberada: MatchZy reserva ese nombre para el veto de mapas.

### Mapas y consola remota

| Comando | Para qué sirve | Permiso |
| --- | --- | --- |
| `!map <mapa>` | Cambia a un mapa instalado y validado. Acepta el nombre completo, como `de_mirage`, o el atajo `mirage`, que se convierte en `de_mirage`. | `@css/changemap` |
| `!rcon <comando>` | Ejecuta un comando en la consola del servidor. | `@css/rcon` |

Los jugadores habituales tienen permiso para cambiar de mapa, pero no para ejecutar RCON. La consola del servidor también puede invocar ambos comandos.

TukiServerCore evita colisiones con MatchZy mediante un traspaso explícito: antes de activar MatchZy, libera `!map` y `!rcon`; mientras MatchZy está activo, ese plugin es el propietario de ambos comandos. Al volver a otro modo, TukiServerCore los registra nuevamente como comandos globales.

## Administración desde el panel

La gestión de roles administrativos se realiza únicamente desde el panel, no mediante comandos del chat. Desde allí se puede:

- conceder y revocar administradores;
- expulsar, matar, banear y desbanear jugadores;
- iniciar, detener, reiniciar y actualizar CS2;
- ejecutar comandos autenticados en la consola del servidor.

No existen comandos de chat `!admin`, `!grant_admin` ni `!revoke_admin`.

## Practice Rounds / Practica Libre

Primero activar `!rounds`. Después, escribir en el **chat**:

| Comando | Para qué sirve |
| --- | --- |
| `!rprac` | Práctica libre con utilidades y dinero de entrenamiento. |
| `!rpistol` | Reinicia con condiciones de ronda de pistolas. |
| `!rhalf` | Reinicia con condiciones de compra media. |
| `!rfull` | Reinicia con condiciones de compra completa. |
| `.clear` o `.c` | Borra humos, molotovs y otras granadas activas; sólo funciona en `!rprac`. |
| `.rethrow` o `.rt` | Repite la última granada lanzada; sólo funciona en `!rprac`. |

## Prefire: usar el menú

1. En el **chat**, escribir `!prefire` y esperar el reinicio del mapa.
2. Cuando Prefire ya esté activo, escribir `!prefire` nuevamente para abrir el menú.
3. Elegir en el menú la ruta, dificultad, modo y armas de los bots.
4. Escribir `!prefire exit` para abandonar la práctica actual.

Atajos útiles del **chat**:

| Comando | Para qué sirve |
| --- | --- |
| `!prefire` | Abre el menú principal. |
| `!prefire prac <número>` | Inicia directamente la ruta indicada. |
| `!prefire df <1-6>` | Cambia la dificultad. |
| `!prefire mode rand` | Usa sólo una selección aleatoria de objetivos. |
| `!prefire mode full` | Usa todos los objetivos de la ruta. |
| `!prefire bw <arma>` | Define el arma de los bots: `rand`, `ump`, `ak`, `sct` o `awp`. |
| `!prefire map <mapa>` | Cambia a otro mapa disponible en Prefire si nadie está practicando. |
| `!prefire exit` | Detiene la práctica actual. |
| `!prefire help` | Muestra los atajos disponibles. |

## Otros plugins del servidor

- **Round Damage Info:** muestra automáticamente el daño al final de la ronda; no requiere comandos.
