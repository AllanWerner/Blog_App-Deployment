# ---------- Etape 1 : base (dépendances) ----------
FROM node:alpine AS build

WORKDIR /app

# On copie d'abord juste la liste des dépendances pour profiter du cache
COPY package*.json ./

# On installe les dépendances 
RUN npm ci

# On copie ensuite le code de l'application
COPY . .

# On build l'application
RUN npm run build


# ---------- Etape 2 : image finale (Nginx uniquement) ----------
FROM nginx:stable

# Copie de l'artéfact dans le dossier nginx
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80