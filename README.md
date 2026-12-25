# todus-tg-bot-runner

Runner **público** que mantiene 24/7 en GitHub Actions al bot de Telegram → toDus,
con **rotación automática cada 5,5 horas**.

El código del bot **no** está en este repo: cada run lo clona desde el repo
**privado** `orrodguez19/todus-tg-bot` usando el secret `GH_TOKEN`.

## Arquitectura

```
┌───────────────────────────┐      clona con GH_TOKEN      ┌──────────────────────────┐
│  orrodguez19/todus-tg-bot │ ───────────────────────────▶ │   GitHub Actions (2/… )  │
│  (repo privado)           │                              │  pip install + python    │
│  código del bot           │                              │  bot.py  ~5,5 h          │
└───────────────────────────┘                              └────────────┬─────────────┘
                                                                        │ gh workflow run
                                                                        ▼ (enciende el
                                                                          siguiente run)
```

## Cómo funciona

1. Cada run **clona el repo privado** con el token del secret `GH_TOKEN`, instala
   las dependencias y arranca `bot.py`.
2. `bot.py` lleva un temporizador interno (`RUN_MAX_SECONDS = 19800 s = 5,5 h`):
   al llegar al límite cancela las transferencias en curso (avisando al usuario),
   cierra limpio y termina el paso.
3. El paso final **relanza** el workflow (`gh workflow run`, con el mismo token):
   el nuevo run queda en espera y arranca en cuanto termina el actual. Así se
   encadena run tras run sin huecos.
4. El grupo de **concurrency** (`todus-bot`) impide que corran dos bots a la vez.
5. De respaldo, un **cron cada 30 min** encola un run por si la cadena se rompió
   (el run en espera más nuevo sustituye a los anteriores).

## Secrets (Settings → Secrets and variables → Actions)

| Secret | Valor |
|---|---|
| `GH_TOKEN` | PAT classic con scope `repo` — clona el repo privado y relanza los runs |
| `SESSION_STRING` | Cadena de sesión de Pyrogram de la cuenta de usuario |
| `BOT_TOKEN` | Token del bot (BotFather) |
| `BOT_SESSION_STRING` | Sesión MTProto exportada del bot (recomendado: evita FloodWait de logins) |
| `TODUS_USER` | Usuario de toDus (la cuenta oficial es `todus`) |
| `TODUS_PASSWORD` | Contraseña de toDus |

## Operación

- **Arrancar ya**: pestaña *Actions → bot → Run workflow*, o
  `gh workflow run bot.yml -R orrodguez19/todus-tg-bot-runner`
- **Parar**: cancela el run en curso desde *Actions* y deshabilita el workflow
  (⋮ en la lista de workflows) para que el cron no lo reviva.
- **Cambiar el código del bot**: edita el repo privado `todus-tg-bot` — el runner
  siempre clona la última versión de `main`.

## Notas

- Los minutos de Actions son gratis e ilimitados en repos públicos; cada run
  dura ~5,5 h, por debajo del límite de 6 h por job.
- GitHub desactiva los workflows programados tras 60 días sin actividad en el
  repo; cualquier commit los reactiva.
- El bot y su documentación completa viven en el repo privado `todus-tg-bot`.
