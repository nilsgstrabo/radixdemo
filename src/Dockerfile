# https://hub.docker.com/_/microsoft-dotnet
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
# FROM rihagtest.azurecr.io/dotnet/sdk:6.0 as build

WORKDIR /source

# copy csproj and restore as distinct layers
COPY *.csproj .
RUN dotnet restore .

# copy everything else and build app
COPY . .
RUN dotnet publish -c release -o /app .

# final stage/image
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled

WORKDIR /app

COPY --from=build /app ./

USER 1001

# CMD ["sh", "run.sh"]
ENTRYPOINT ["dotnet", "src.dll"]
