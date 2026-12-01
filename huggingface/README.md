# Despliegue en Hugging Face Spaces

La app también se publica en un Space de Hugging Face con SDK **Docker**. El Space solo contiene el
[`Dockerfile`](Dockerfile) de esta carpeta y su propio `README.md` con esta cabecera:

```yaml
---
title: Scoring de crédito explicable
emoji: 💳
colorFrom: gray
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---
```

El `Dockerfile` descarga este repo de GitHub al construirse, instala `app/requirements.txt` y arranca
Streamlit en el puerto 7860. Para publicar cambios: push a `main` y, en el Space, *Settings → Factory rebuild*
(o *Restart*).
