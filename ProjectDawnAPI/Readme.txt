docker build -t projectdawnapi 
docker run -p 8090:8080 -e ASPNETCORE_ENVIRONMENT=Development projectdawnapi