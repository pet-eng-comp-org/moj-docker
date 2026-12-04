# Imagem "web" do moj-docker: o nginx com o vhost e os arquivos estáticos do cdmoj.
# Contexto de build = a raiz do repositório (precisa de imagens/web e de vendor/cdmoj).
FROM nginx:1.30.8-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3
COPY imagens/web/moj.conf /etc/nginx/conf.d/default.conf
COPY imagens/web/moj-app.snippet /etc/nginx/moj-app.snippet
COPY imagens/web/20-moj-real-ip.sh /docker-entrypoint.d/20-moj-real-ip.sh
COPY vendor/cdmoj/web /moj/cdmoj/web
COPY vendor/cdmoj/docs /moj/cdmoj/docs
