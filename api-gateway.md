ruta iniciar api gateway

sudo nginx -s stop -c /workspaces/Finances_API/app/Api-Gateway/nginx.conf 2>/dev/null
sudo nginx -c /workspaces/Finances_API/api-gateway/nginx.conf