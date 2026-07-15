# Comandos de scrims con MatchZy

Esta guía reúne los comandos de MatchZy para partidos, scrims y práctica de utilidades.

## Entrar y activar MatchZy

1. Conectarse al servidor desde la consola de CS2:

   ```text
   password tuki26
   connect 190.17.107.4:27015
   ```

2. Escribir `!modo matchzy` en el **chat del juego** y esperar que el mapa se reinicie.

## MatchZy

Usar `!modo matchzy` para cargarlo. MatchZy acepta estos comandos con `.` y, en la mayoría de los casos, también con `!` (por ejemplo, `.ready` o `!ready`).

### Durante un partido

| Comando | Para qué sirve |
| --- | --- |
| `.ready` (`.r`) | Marca al jugador como listo. |
| `.unready` (`.ur`, `.notready`) | Quita el estado de listo. |
| `.forceready` | Marca como listo a todo el equipo; sólo funciona en partidas configuradas mediante JSON/Get5. |
| `.pause` | Solicita una pausa durante el tiempo de congelación; puede ser táctica o normal según la configuración del servidor. |
| `.tech` | Solicita una pausa técnica durante el tiempo de congelación. |
| `.unpause` | Solicita reanudar la partida; ambos equipos deben usarlo. |
| `.stay` | Mantiene el lado actual después de ganar la ronda de cuchillos. |
| `.switch` o `.swap` | Cambia de lado después de ganar la ronda de cuchillos. |
| `.stop` | Restaura la copia de seguridad de la ronda actual; ambos equipos deben usarlo. |
| `.tac` | Inicia un tiempo muerto táctico. |
| `.coach <lado>` | Entra como entrenador del lado indicado; por ejemplo, `.coach t`. |
| `.uncoach` | Abandona el puesto de entrenador. |

### Modo práctica de MatchZy

Un administrador inicia este modo con `.prac`. Después se pueden usar estos comandos:

| Comando | Para qué sirve |
| --- | --- |
| `.spawn <número>` | Teletransporta al spawn competitivo indicado del equipo actual. |
| `.ctspawn <número>` (`.cts`) | Teletransporta al spawn competitivo CT indicado. |
| `.tspawn <número>` (`.ts`) | Teletransporta al spawn competitivo T indicado. |
| `.bestspawn` / `.worstspawn` | Teletransporta al spawn más cercano / más lejano del equipo actual. |
| `.bestctspawn` / `.worstctspawn` | Teletransporta al spawn CT más cercano / más lejano. |
| `.besttspawn` / `.worsttspawn` | Teletransporta al spawn T más cercano / más lejano. |
| `.showspawns` / `.hidespawns` | Muestra / oculta los spawns competitivos. |
| `.bot` | Añade un bot en la posición actual. |
| `.crouchbot` (`.cbot`) | Añade un bot agachado en la posición actual. |
| `.boost` / `.crouchboost` | Añade un bot de pie / agachado y coloca al jugador encima. |
| `.ct`, `.t`, `.spec` | Cambia al jugador al equipo solicitado. |
| `.fas` o `.watchme` | Envía a todos los demás jugadores a espectadores. |
| `.nobots` | Elimina todos los bots. |
| `.clear` | Elimina humos, molotovs e incendiarias activas. |
| `.fastforward` (`.ff`) | Adelanta el tiempo del servidor hasta los 20 segundos. |
| `.noflash` (`.noblind`) | Activa o desactiva la inmunidad a las cegadoras. |
| `.dryrun` (`.dry`) | Activa el modo de simulación. |
| `.god` | Activa el modo dios. |
| `.break` | Rompe las entidades destructibles del mapa. |
| `.solid` | Activa o desactiva `mp_solid_teammates`. |
| `.impacts` | Activa o desactiva `sv_showimpacts`. |
| `.traj` | Activa o desactiva la previsualización de trayectoria de granadas. |

#### Granadas y posiciones guardadas

| Comando | Para qué sirve |
| --- | --- |
| `.savenade <nombre> [descripción]` (`.sn`) | Guarda una alineación de granada. |
| `.loadnade <nombre>` | Carga una alineación guardada. |
| `.deletenade <nombre>` (`.dn`) | Elimina una alineación guardada. |
| `.importnade <código>` (`.in`) | Importa una alineación mediante su código. |
| `.listnades [filtro]` (`.lin`) | Lista todas las alineaciones o sólo las que coinciden con el filtro. |
| `.rethrow` (`.rt`) | Repite la última granada lanzada. |
| `.timer` | Inicia el cronómetro; al repetirlo, lo detiene y muestra el tiempo. |
| `.last` | Vuelve a la posición desde la que se lanzó la última granada. |
| `.back <número>` | Vuelve a una posición del historial de granadas. |
| `.delay <segundos>` | Asigna un retraso a la última granada para `.rethrow` o `.throwindex`. |
| `.throwindex <índice> [índice...]` | Lanza una o varias granadas del historial; por ejemplo, `.throwindex 1 2`. |
| `.lastindex` | Muestra el índice de la última granada lanzada. |
| `.rethrowsmoke` | Repite el último humo. |
| `.rethrownade` | Repite la última granada HE. |
| `.rethrowflash` | Repite la última cegadora. |
| `.rethrowmolotov` | Repite el último molotov. |
| `.rethrowdecoy` | Repite el último señuelo. |

### Administración de MatchZy

Estos comandos requieren permisos de administrador:

| Comando | Para qué sirve |
| --- | --- |
| `.start` | Fuerza el inicio del partido. |
| `.restart` (`.endmatch`, `.forceend`) | Reinicia o finaliza el partido actual. |
| `.forcepause` (`.fp`) | Fuerza una pausa que los jugadores no pueden reanudar. |
| `.forceunpause` (`.fup`) | Fuerza la reanudación del partido. |
| `.restore <ronda>` | Restaura la copia de seguridad de la ronda indicada. |
| `.skipveto` (`.sv`) | Omite la fase de veto actual. |
| `.roundknife` (`.rk`) | Activa o desactiva la ronda de cuchillos. |
| `.playout` | Activa o desactiva que se jueguen todas las rondas, aunque ya haya un ganador. |
| `.whitelist` | Activa o desactiva la lista blanca configurada en `cfg/MatchZy/whitelist.cfg`. |
| `.readyrequired <número>` | Define cuántos jugadores listos se requieren; `0` exige que estén listos todos los conectados. |
| `.settings` | Muestra la configuración actual de MatchZy. |
| `.map <mapa>` | Cambia el mapa. |
| `.asay <mensaje>` | Envía un mensaje de administrador al chat general. |
| `.reload_admins` | Recarga los administradores desde `admins.json`. |
| `.team1 <nombre>` / `.team2 <nombre>` | Cambia el nombre del equipo 1 / equipo 2. |
| `.prac` (`.tactics`) | Inicia el modo práctica de MatchZy. |
| `.exitprac` | Sale del modo práctica y vuelve al modo partido. |
| `.rcon <comando>` | Envía un comando al servidor. |
