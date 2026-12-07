docker build -f ./ProjectDawnAPI/Dockerfile -t projectdawnapi .
docker run -p 8090:8080 --name projectdawnapi  -e ASPNETCORE_ENVIRONMENT=Development projectdawnapi