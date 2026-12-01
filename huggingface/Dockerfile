# Space de Hugging Face (SDK Docker) que publica la app de Streamlit de este repo.
# En el Space solo hace falta este Dockerfile: descarga el código de GitHub al construirse,
# así que cada «Restart» o «Factory rebuild» del Space coge la última versión del repo.
FROM python:3.12-slim

RUN apt-get update && apt-get install -y --no-install-recommends git libgomp1 \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 1000 user
USER user
ENV HOME=/home/user PATH=/home/user/.local/bin:$PATH
WORKDIR /home/user

# Cambia cuando hay un commit nuevo en main, así Docker no reutiliza un código viejo.
ADD --chown=user https://api.github.com/repos/mmartinezvaras/credit-scoring/commits/main /tmp/ultimo_commit.json
RUN git clone --depth 1 https://github.com/mmartinezvaras/credit-scoring.git proyecto
WORKDIR /home/user/proyecto
RUN pip install --no-cache-dir --user -r app/requirements.txt

EXPOSE 7860
CMD ["streamlit", "run", "app/app.py", "--server.port=7860", "--server.address=0.0.0.0", \
     "--server.headless=true", "--browser.gatherUsageStats=false"]
