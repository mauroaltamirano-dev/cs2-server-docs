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

## Cambiar el modo del servidor

Escribir en el **chat**.

| Comando | Para qué sirve |
| --- | --- |
| `!default` | Vuelve al modo normal y desactiva los plugins de entrenamiento. |
| `!matchzy` | Reinicia el mapa y carga MatchZy para partidos o scrims. |
| `!rounds` | Reinicia el mapa y carga Practice Rounds. |
| `!prefire` | Si Prefire está inactivo, reinicia el mapa y lo carga. Si ya está activo, abre el menú de OpenPrefirePrac. |
| `!map de_mapa` | Cambia de mapa; por ejemplo, `!map de_mirage`. |

`!modo ...` no está disponible. TukiServerCore tampoco registra `!prac`: MatchZy puede usar ese comando dentro de su propio flujo de práctica.

Los comandos completos de MatchZy están en [Comandos de scrims](COMANDOS_SCRIMS.md).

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

## Apéndice: RCON para administradores

RCON permite enviar órdenes directamente a la consola del servidor.

### Desde el chat del servidor

```text
!rcon <comando_del_servidor>
```

Ejemplo de consulta:

```text
!rcon mp_restartgame 1
```
