FROM ghcr.io/microsoft/garnet:latest
USER root
RUN install -d -m 0700 -o app -g app /opt/garnet-runtime
COPY start-garnet.sh wait-garnet.sh /usr/local/bin/
USER app
WORKDIR /opt/garnet-runtime
EXPOSE 6379
ENTRYPOINT ["/bin/sh", "/usr/local/bin/start-garnet.sh"]
