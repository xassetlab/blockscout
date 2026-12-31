# A imagem oficial do visualizer para arm64 (tag `main`) não inicia: o binário
# foi compilado com glibc 2.39 e a base dela (Debian 12) tem a 2.36. Aqui o mesmo
# binário roda sobre o Debian 13. Fixada por digest porque `main` muda sem aviso.
# Quando o upstream corrigir, volte a usar services/visualizer.yml.
FROM ghcr.io/blockscout/visualizer:main@sha256:e4d0ba61e6b5bf70a6b5977e673f332be16272dcb97ddf16dea10c067e7f926a AS upstream

FROM node:22-trixie-slim
WORKDIR /usr/src/
RUN PUPPETEER_SKIP_DOWNLOAD=true npm install -g sol2uml@2.5.26 && npm cache clean --force
COPY --from=upstream /usr/src/visualizer-server ./
USER node
ENTRYPOINT ["./visualizer-server"]
