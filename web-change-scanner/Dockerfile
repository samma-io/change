FROM mcr.microsoft.com/playwright:v1.59.1-jammy@sha256:8a0360d39d1973be506dd59002904a774f6d697d4946c94063b3fd006461c8ff

ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright

WORKDIR /code

COPY code/ /code/

RUN npm ci --omit=dev

RUN mkdir /out

CMD ["node", "scan.js"]
