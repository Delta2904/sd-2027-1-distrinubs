# Distrinubs

Juez en línea para práctica y concursos de programación competitiva. Proyecto final de la asignatura Sistemas Distribuidos (FI-UNAM, 2027-1).

Este es el README de `main`. Aquí está lo que se lee sin el código: este README, el PRD y el reporte final. El código está en las ramas de cada etapa.

## Empieza aquí

| Qué | Dónde |
|---|---|
| Reporte final: problema, diagramas, decisiones, manejo de fallas, cómo levantarlo, qué falta y quién hizo qué | [docs/reporte-final.pdf](docs/reporte-final.pdf) |
| Código que se entrega | Rama [`02-separacion`](https://github.com/Delta2904/sd-2027-1-distrinubs/tree/02-separacion), tag [`02-cierre`](https://github.com/Delta2904/sd-2027-1-distrinubs/tree/02-cierre) |
| Qué hace, qué no hace y cómo se levanta, en detalle | [README de `02-separacion`](https://github.com/Delta2904/sd-2027-1-distrinubs/blob/02-separacion/README.md) |
| Requisitos y decisiones | [docs/PRD-Distrinubs.md](docs/PRD-Distrinubs.md) |

## Qué es

Los alumnos envían una solución a un problema. El sistema la evalúa contra casos de prueba, con límite de tiempo, y publica el veredicto: Accepted, Wrong Answer, Time Limit Exceeded, Runtime Error o error de compilación. Con los envíos construye una tabla de posiciones.

Los usuarios son alumnos, organizadores y administradores. El requisito que persigue es la evaluación correcta y consistente: ningún envío aceptado se pierde ni cuenta dos veces, y un envío es "recibido" solo después de quedar guardado en disco.

## Estado final

El proyecto se construyó en dos etapas, cada una en su rama y cerrada con un tag.

| Rama | Qué es | Tag |
|---|---|---|
| `01-monolito` | Una sola aplicación Java con PostgreSQL y la cola de envíos en la base. Queda de respaldo | `01-cierre` |
| `02-separacion` | El monolito separado en servicios, con gateway, directorio, balanceador y cola. Es la versión que se entrega | `02-cierre` |

**Lo que hace la etapa 2:**

- Servicios `identidad`, `envios`, `evaluacion` y `concursos`, detrás de un gateway en 2 réplicas, con nginx como entrada única, Eureka como directorio y RabbitMQ entre envíos y evaluación. Todo corre con Docker Compose en una computadora, sobre una base PostgreSQL.
- Inicio de sesión con token firmado, que se valida en el gateway y otra vez al recibir el envío. Si `identidad` no responde, se rechaza en lugar de aceptar sin validar.
- Envío idempotente: un reintento con el mismo identificador devuelve el mismo envío.
- Evaluación en varios workers con lease: si uno muere a media evaluación, otro retoma el envío y lo evalúa una sola vez.
- Circuit breaker en el gateway, id de correlación en los logs y una demo de fallas que rompe tres cosas sobre los contenedores reales.

**Lo que no hace:** `marcador` como servicio con Redis, lenguajes además de Python 3, sandbox por envío, límite de memoria, evaluación final e interfaz de organizador. El detalle está en el reporte y en el README de `02-separacion`.

**Lo que se midió el 28/11/2026, desde cero:** los 12 contenedores quedan sanos en 32 s con las imágenes ya construidas; pasan las 124 pruebas de los siete módulos; la demo de fallas pasó sus tres casos en tres corridas seguidas, y del worker muerto al veredicto pasaron de 24 a 25 s.

## Cómo se levanta

Requisito: Docker con Docker Compose.

```bash
git clone https://github.com/Delta2904/sd-2027-1-distrinubs.git
cd sd-2027-1-distrinubs
git checkout 02-cierre
cp .env.ejemplo .env
docker compose up -d --build
```

En PowerShell, el cuarto comando es `Copy-Item .env.ejemplo .env`. La entrada es `http://localhost:8080`. Las cuentas de prueba, los scripts de demostración y qué hacer si algo falla están en el README de `02-separacion`.

## Quiénes somos

Equipo Distrinubs. El reparto es el del plan de trabajo de la etapa 2: cada quien fue dueño de su área completa y defiende un tema.

| Integrante | GitHub | Área en la etapa 2 | Defiende |
|---|---|---|---|
| Calderón Gutiérrez Victor Emiliano | [@Delta2904](https://github.com/Delta2904) | `evaluacion`, nginx, Eureka, el `docker-compose.yml`, el circuit breaker y la integración. Coordina el proyecto | Fallas, reentrega, directorio, balanceador y datos |
| Contreras del Ángel Diego Adrián | [@diegocontrras](https://github.com/diegocontrras) | El front, la demo de fallas y la observabilidad mínima | Qué ve el usuario cuando algo falla |
| Medrano Solano Enrique | [@Quique1409](https://github.com/Quique1409) | `envios`, la mensajería, `identidad` y el filtro del token | Operaciones entre servicios y autenticación |
| Rodríguez Zamora Joshua | [@JoshRozam](https://github.com/JoshRozam) | `concursos`, el `gateway` y `marcador` con Redis | Gateway y caché |

## Documentación

- [docs/reporte-final.pdf](docs/reporte-final.pdf): el reporte final del proyecto.
- [docs/PRD-Distrinubs.md](docs/PRD-Distrinubs.md): problema, alcance, decisiones de arquitectura y bitácora de cambios de enfoque, como quedó al cierre de la etapa 2. La bitácora se escribió en las ramas de etapa; en `main` no se agregan entradas. El plan de trabajo que menciona está en [`02-separacion`](https://github.com/Delta2904/sd-2027-1-distrinubs/blob/02-separacion/docs/PLAN.md).
- Ligado al código, en `02-separacion`: [arquitectura](https://github.com/Delta2904/sd-2027-1-distrinubs/blob/02-separacion/docs/arquitectura.md), [comandos de la demo](https://github.com/Delta2904/sd-2027-1-distrinubs/blob/02-separacion/docs/demo.md), [evidencia de la verificación](https://github.com/Delta2904/sd-2027-1-distrinubs/tree/02-separacion/docs/evidencia) y [la presentación](https://github.com/Delta2904/sd-2027-1-distrinubs/blob/02-separacion/docs/pitch-distrinubs.pptx).
- [CLAUDE.md](CLAUDE.md): reglas para los agentes que trabajan en el repositorio.
- Referencia de la asignatura: [mexi-banco](https://github.com/OscarRuiz21/mexi-banco), con una rama por etapa.
