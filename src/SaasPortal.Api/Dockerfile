# Build context: repository root
#   docker build -f src/SaasPortal.Api/Dockerfile -t saas-portal-api .

# ---- Build stage ----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Restore first so the layer is cached when only code changes
COPY global.json Directory.Build.props ./
COPY src/SaasPortal.Api/SaasPortal.Api.csproj src/SaasPortal.Api/
RUN dotnet restore src/SaasPortal.Api/SaasPortal.Api.csproj

COPY src/ src/
RUN dotnet publish src/SaasPortal.Api/SaasPortal.Api.csproj \
    --configuration Release \
    --no-restore \
    --output /app/publish

# ---- Runtime stage ----
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080

# Run as the non-root user that ships with the .NET images
USER $APP_UID

COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "SaasPortal.Api.dll"]
