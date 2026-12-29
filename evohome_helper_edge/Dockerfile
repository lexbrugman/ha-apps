FROM ghcr.io/home-assistant/base-python:3.15-alpine3.24@sha256:028776e0357d99735476e66e60c324034b456ef65c43d76fb4e249df27ff98e6

WORKDIR /opt/evohome-helper

COPY ./rootfs/. ./

RUN chmod +x ./run.sh ./src/main.py
RUN pip3 install --no-cache-dir poetry \
    && poetry config virtualenvs.create false \
    && poetry install --only main --no-root --no-interaction --no-ansi

CMD [ "./run.sh" ]
