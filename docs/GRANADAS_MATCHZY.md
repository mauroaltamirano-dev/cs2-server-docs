# Granadas y lineups con MatchZy

Esta guía explica cómo practicar, guardar y repetir granadas. Los comandos marcados como **administrador** modifican las referencias globales del servidor.

## Inicio rápido

1. Activá MatchZy desde el chat:

   ```text
   !matchzy
   ```

2. Entrá al modo práctica:

   ```text
   .tactics
   ```

3. Acercate a un marcador global del piso y presioná **E**. MatchZy restaura la posición de pie y la dirección de la mira guardada.

Si hay varias granadas en el mismo lugar, se abre un menú para elegir cuál cargar.

## Referencias globales

### Usar una referencia

- Acercate al marcador del piso y presioná **E**.
- También podés cargarla por nombre:

  ```text
  .loadnade smoke_puerta
  ```

| Comando | Acceso | Para qué sirve |
| --- | --- | --- |
| `.listnades [filtro]` (`.lin`) | Jugadores | Lista las referencias disponibles o filtra por nombre. |
| `.loadnade <nombre>` (`.ln`) | Jugadores | Carga la posición y la mira de una referencia guardada. |
| `.importnade <código>` (`.in`) | Jugadores | Importa una referencia desde un código compatible. |

### Guardar una referencia global

> **Solo administradores.** `.globalnades` es un interruptor: activalo antes de guardar y desactivalo inmediatamente después.

```text
.globalnades
.savenade smoke_puerta "Jumpthrow desde puerta"
.globalnades
```

La sintaxis es `.savenade <nombre> [descripción]` (`.sn`). Usá un nombre breve y una descripción que explique el lanzamiento.

> **Importante:** dejar `.globalnades` activo puede hacer que otras granadas se guarden globalmente por error.

### Eliminar una referencia global

> **Solo administradores.** Para la eliminación posicional, parate sobre el marcador.

```text
.deletenade
```

Repetí `.deletenade` dentro de los **5 segundos** para confirmar. Si hay referencias superpuestas, MatchZy muestra un menú para elegir.

Para eliminar una referencia por nombre con el flujo heredado:

```text
.globalnades
.deletenade smoke_puerta
.globalnades
```

Recordá desactivar `.globalnades` al terminar.

## Repetir lanzamientos

| Comando | Para qué sirve |
| --- | --- |
| `.rethrow` (`.rt`) | Repite la última granada. |
| `.rethrowsmoke` | Repite el último humo. |
| `.rethrowflash` | Repite la última cegadora. |
| `.rethrownade` | Repite la última granada HE. |
| `.rethrowmolotov` | Repite el último molotov. |
| `.rethrowdecoy` | Repite el último señuelo. |
| `.last` | Vuelve a la posición del último lanzamiento. |
| `.back <índice>` | Vuelve a una posición del historial. |
| `.lastindex` | Muestra el índice del último lanzamiento. |
| `.throwindex <i> <j> ...` | Repite una o varias entradas del historial. |
| `.delay <segundos>` | Cambia el retraso de la granada lanzada más recientemente. |
| `.timer` | Inicia el cronómetro; al repetirlo, lo detiene y muestra el tiempo. |

### Bindear teclas de granadas

Los binds usan los comandos de consola con el prefijo `css_`. Reemplazá `TECLA` por la tecla que quieras usar:

```text
bind "TECLA" "css_rethrow"
```

Por ejemplo, para repetir la última granada con `mouse5`:

```text
bind "mouse5" "css_rethrow"
```

| Comando de consola | Para qué sirve |
| --- | --- |
| `css_rethrow` | Repite la última granada. |
| `css_rethrowsmoke` | Repite el último humo. |
| `css_rethrowflash` | Repite la última cegadora. |
| `css_rethrownade` | Repite la última granada HE. |
| `css_rethrowmolotov` | Repite el último molotov. |
| `css_rethrowdecoy` | Repite el último señuelo. |
| `css_last` | Vuelve a la posición y al ángulo del último lanzamiento. |
| `css_back <índice>` | Vuelve a una posición del historial. |
| `css_throwindex <n>` | Repite una granada concreta del historial. |
| `css_lastindex` | Muestra el último índice. |
| `css_delay <segundos>` | Añade una demora a la última granada. |
| `css_savenade` | Guarda la posición actual. |
| `css_loadnade <nombre>` | Carga una referencia guardada. |
| `css_listnades` | Lista las referencias disponibles. |
| `css_deletenade <nombre>` | Elimina una referencia guardada. |
| `css_traj` | Activa o desactiva la trayectoria. |
| `css_clear` | Limpia las granadas activas. |

Para practicar una misma lineup rápidamente, podés combinar estos binds:

```text
bind "mouse5" "css_rethrow"
bind "mouse4" "css_last"
```

Primero tirá la granada. Después, `mouse5` la reproduce y `mouse4` te devuelve a la posición desde donde la lanzaste.

### Repetir varias granadas a la vez

`.throwindex` trabaja con el **historial de lanzamientos**, no con nombres de `.loadnade`. Recorre todos los índices indicados y programa cada granada con su propio `Delay` guardado:

- `Delay` igual a `0`: las granadas se disparan en el mismo momento de activación.
- `Delay` positivo: las granadas forman una secuencia.

Receta práctica:

1. Lanzá la primera granada y ejecutá `.lastindex`; anotá el índice.
2. Lanzá la siguiente y ejecutá `.lastindex` nuevamente.
3. Si esa última granada debe salir más tarde, aplicá el retraso **inmediatamente**:

   ```text
   .delay 1.5
   ```

4. Repetí el proceso para las demás granadas.
5. Ejecutá los índices juntos:

   ```text
   .throwindex 3 4 5
   ```

`.delay` modifica **solamente la granada lanzada más recientemente**. El historial pertenece a cada jugador y a la sesión actual; todos los índices usados deben existir.

## Posición y entorno de práctica

| Comando | Para qué sirve |
| --- | --- |
| `.savepos` | Guarda la posición actual. |
| `.loadpos` | Vuelve a la posición guardada. |
| `.clear` | Elimina humos, molotovs e incendiarias activas. |
| `.bot` | Añade un bot en la posición actual. |
| `.crouchbot` (`.cbot`) | Añade un bot agachado en la posición actual. |
| `.nobots` | Elimina todos los bots. |
| `.impacts` | Activa o desactiva los impactos visibles. |
| `.traj` | Activa o desactiva la trayectoria de las granadas. |
| `.noflash` (`.noblind`) | Activa o desactiva la inmunidad a las cegadoras. |
| `.solid` | Activa o desactiva la colisión entre compañeros. |

## Cómo probar la repetición múltiple

- [ ] Lanzá tres granadas y comprobá sus índices con `.lastindex`.
- [ ] Dejá dos con retraso `0` y aplicá `.delay 1.5` inmediatamente después de lanzar la tercera.
- [ ] Ejecutá `.throwindex <i> <j> <k>` con esos índices.
- [ ] Confirmá que las dos primeras se activan juntas y la tercera aproximadamente 1,5 segundos después.
- [ ] Verificá que un índice inexistente no pueda reproducirse.

Esta lista describe el resultado esperado; no sustituye una prueba en el servidor activo.

## Más comandos

Consultá [Comandos de scrims con MatchZy](COMANDOS_SCRIMS.md) para partidos, spawns y administración general.
