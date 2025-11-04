FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["eShopOnWeb.Gateway/eShopOnWeb.Gateway.csproj", "eShopOnWeb.Gateway/"]
RUN dotnet restore "eShopOnWeb.Gateway/eShopOnWeb.Gateway.csproj"
COPY . .
WORKDIR "/src/eShopOnWeb.Gateway"
RUN dotnet build "./eShopOnWeb.Gateway.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./eShopOnWeb.Gateway.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

ENV ASPNETCORE_URLS=http://+:8080
ENV GlobalConfiguration__BaseUrl=http://localhost:8080
ENV Routes__0__DownstreamHostAndPorts__0__Host=localhost
ENV Routes__0__DownstreamHostAndPorts__0__Port=8089

ENTRYPOINT ["dotnet", "eShopOnWeb.Gateway.dll"]
