FROM nginx:alpine

# Proves the build context works: this file must come from the repo
COPY index.html /usr/share/nginx/html/index.html

# Proves RUN steps execute during the build
RUN echo "Built on $(date -u)" > /usr/share/nginx/html/build-info.txt

EXPOSE 80
