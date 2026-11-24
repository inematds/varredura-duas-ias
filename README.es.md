# Análisis con dos IA

[![Análisis con dos IA](guia/assets/banner.jpg)](https://inematds.github.io/varredura-duas-ias/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Uso defensivo:** ejecútalo solo en TUS repositorios. El kit solo lee: no corrige, no hace commits y no envía código a ningún lugar, excepto a las dos IA de tu suscripción.

## Qué es

Desarrollas con IA y no sabes si el código que se agregó esta semana abrió una puerta para una intrusión. Este kit toma **solo el código nuevo** de cada repositorio que cambió en los últimos días y se lo entrega a **dos IA de empresas diferentes**, Codex y Claude, cada una sin ver la respuesta de la otra. Lo que **ambas** encuentren en el mismo archivo, cerca de la misma línea, pasa a la parte superior del informe como hallazgo de alta confianza. Antes de las IA se ejecuta una comprobación fija, sin IA, que busca claves en el código, `shell=True`, servicios expuestos a la red y otros patrones peligrosos. Funciona con la suscripción, sin clave de API, y puede ejecutarse automáticamente cada semana.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/varredura-duas-ias/guia/**

## Empieza con tres comandos

```bash
git clone https://github.com/inematds/varredura-duas-ias ~/varredura-duas-ias
cd ~/varredura-duas-ias
python3 varredura.py --raiz ~/projetos --dias 7 --saida ~/varredura/$(date +%F)
```

Abre `~/varredura/<data>/relatorio.md`. Para un solo repositorio: `--repo ~/meu-app`.

## Lo que medimos en la práctica

**App de demostración con 6 fallas intencionales** (`bash exemplos/gerar-demo.sh`, [informe](exemplos/demo/relatorio.md)): secreto en el código, SQL construido con el texto del usuario, comando del sistema con el texto del usuario, lectura de cualquier archivo del servidor, servidor expuesto a la red con el depurador activado y comentario de un cliente convertido en HTML. **Codex y Claude encontraron las 6**, cada uno por su cuenta, en las mismas líneas. La comprobación fija, sin IA, detectó 4 señales.

**Cinco repositorios reales de una semana de trabajo** (el informe no se publica porque un hallazgo de seguridad real es un mapa para quien quiera atacar):

- 5 hallazgos en los que coincidieron ambas IA, todos de gravedad media. Los principales: un workflow de publicación que usa versiones que pueden cambiar sin aviso, un nombre de archivo externo que podía salir de la carpeta y un CSV que se convierte en fórmula al abrirlo en una hoja de cálculo.
- Codex encontró muchas más cosas por su cuenta (hasta 8 en un repositorio) y tardó de 14 a 78 s por repositorio. Claude tardó de 7 a 14 s y encontró menos. Por eso importa cruzar los resultados: vale la pena revisar lo que vio una sola IA y corregir lo que encontraron ambas.

## El proceso, de principio a fin

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Elegir dónde revisar (una carpeta con varios repositorios o un repositorio) | `--raiz ~/projetos` o `--repo ~/app` | 🧠 tú |
| 2 | Obtener el código nuevo del período (solo código, sin `node_modules`, sin `.min.js`, con un límite de tamaño) | automático | ⚙️ script |
| 3 | Comprobación fija, sin IA | automático | ⚙️ script |
| 4 | Las dos IA revisan el mismo fragmento, en paralelo | automático | 🤖 `codex exec` + 🤖 `claude -p` |
| 5 | Cruzar resultados: mismo archivo, hasta 6 líneas de distancia = «ambas» | automático | ⚙️ script |
| 6 | Leer el informe de arriba abajo | `relatorio.md` | 🧠 tú |
| 7 | Corregir: hacer una copia de respaldo, un elemento a la vez y probar | en tu proyecto | 🧠 tú |
| 8 | Dejarlo funcionando cada semana (opcional) | `systemd/` o cron, más abajo | ⚙️ temporizador |

## Cada semana, automáticamente

Con cron (lunes a las 7:30):

```bash
crontab -e
30 7 * * 1 cd ~/varredura-duas-ias && python3 varredura.py --raiz ~/projetos --dias 7 --saida ~/varredura/$(date +\%F) >/dev/null 2>&1
```

O con el systemd del usuario: copia `systemd/varredura-semanal.*` a `~/.config/systemd/user/`, ajusta las rutas y ejecuta `systemctl --user enable --now varredura-semanal.timer`.

Para recibir una notificación **solo cuando haya un hallazgo grave**, usa `--avisar "<comando>"`: el comando recibe una frase de resumen como argumento (por ejemplo, un script que envía un mensaje a tu Telegram).

## Opciones

| opción | predeterminado | para qué |
|---|---|---|
| `--dias` | 7 | período de tiempo |
| `--max-repos` | 15 | límite de repositorios por ejecución (primero, los que cambiaron más recientemente) |
| `--teto` | 60000 | caracteres de diff por repositorio (el informe avisa si se truncó) |
| `--ias` | `codex,claude` | usar una sola, si quieres |
| `--avisar` | — | comando que se ejecuta cuando hay un hallazgo grave |

Modelos: `VARREDURA_CLAUDE_MODELO` (predeterminado `sonnet`) y `VARREDURA_CODEX_MODELO` (el predeterminado de tu Codex).

## Lo que no hace

No reemplaza a un especialista cuando el sistema almacena datos sensibles o dinero. En esos casos, una consulta de una o dos horas con alguien de seguridad vale la pena. Tampoco revisa las dependencias, la máquina ni el servidor. Para la máquina, consulta [corrija-antes](https://inematds.github.io/corrija-antes/guia/).

## Requisitos

Python 3.9+, git, Codex CLI y Claude Code con la sesión iniciada mediante la suscripción. Pruebas sin IA: `python3 -m unittest discover testes`.

## Licencia

MIT.