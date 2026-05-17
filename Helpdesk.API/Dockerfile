FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Helpdesk.API/Helpdesk.API.csproj", "Helpdesk.API/"]
COPY ["Helpdesk.Core/Helpdesk.Core.csproj", "Helpdesk.Core/"]
COPY ["Helpdesk.Infrastructure/Helpdesk.Infrastructure.csproj", "Helpdesk.Infrastructure/"]
RUN dotnet restore "Helpdesk.API/Helpdesk.API.csproj"
COPY . .
WORKDIR "/src/Helpdesk.API"
RUN dotnet build "Helpdesk.API.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Helpdesk.API.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Helpdesk.API.dll"]
