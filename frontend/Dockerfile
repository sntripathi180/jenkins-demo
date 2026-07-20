FROM nginx:alpine

# Copy static site into nginx's serving directory
COPY src/ /usr/share/nginx/html/

# Replace default nginx config with our custom one (adds the /api proxy)
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
