# Despliegue opcional en Hugging Face Spaces

La app está publicada en **Streamlit Community Cloud**: https://scoring-credito-marcos.streamlit.app

Esta carpeta deja preparado un despliegue alternativo en un Space de Hugging Face con SDK **Docker**
(Hugging Face exige un plan de pago para los Spaces Docker). El Space solo necesitaría el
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
