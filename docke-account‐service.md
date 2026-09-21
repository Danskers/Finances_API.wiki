docker ps

cd /workspaces/Finances_API/Backend/account-service
docker build -t account-service .


docker run -p 8001:8000 \
  -e SECRET_KEY="tu-secret-key-real" \
  -e DATABASE_URL="sqlite:////app/data/finanzas1.sqlite3" \
  account-service