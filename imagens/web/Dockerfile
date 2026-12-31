# Imagem "web" do moj-docker: o nginx com o vhost e os arquivos estáticos do cdmoj.
# Contexto de build = a raiz do repositório (precisa de imagens/web e de vendor/cdmoj).
FROM nginx:1.30.9-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce
COPY imagens/web/moj.conf /etc/nginx/conf.d/default.conf
COPY imagens/web/moj-app.snippet /etc/nginx/moj-app.snippet
COPY imagens/web/20-moj-real-ip.sh /docker-entrypoint.d/20-moj-real-ip.sh
COPY vendor/cdmoj/web /moj/cdmoj/web
COPY vendor/cdmoj/docs /moj/cdmoj/docs
