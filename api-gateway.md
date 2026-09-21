ruta iniciar api gateway

Comando para iniciar el gateway
sudo nginx -c /workspaces/Finances_API/api-gateway/nginx.conf


reiniciar despues de editar
sudo nginx -s reload -c /workspaces/Finances_API/api-gateway/nginx.conf


apagar 

sudo nginx -s stop -c /workspaces/Finances_API/api-gateway/nginx.conf
