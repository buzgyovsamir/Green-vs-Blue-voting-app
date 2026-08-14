FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src
COPY . .

RUN dotnet restore worker/dotnet/Worker/Worker.csproj
RUN dotnet publish -c Release -o /app/publish worker/dotnet/Worker/Worker.csproj

FROM mcr.microsoft.com/dotnet/runtime:8.0

WORKDIR /app
COPY --from=build /app/publish .

ENTRYPOINT ["dotnet", "Worker.dll"]