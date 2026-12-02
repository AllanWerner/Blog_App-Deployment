FROM node:alpine

WORKDIR /app

# On copie d'abord juste la liste des dépendances pour profiter du cache
COPY package*.json ./

# On installe les dépendances
RUN npm ci

# On copie ensuite le code de l'application
COPY . .

EXPOSE 4000

# On lance le service
CMD ["node", "index.js"]
