# Imagem base LTS do Node (mais compatível)
FROM node:lts

# Define o diretório de trabalho
WORKDIR /app

# Copia apenas os arquivos de dependências
COPY package*.json ./

# Instala dependências
RUN npm install

# Copia o restante do código
COPY . .

# Para desenvolvimento: rodar Vite no dev mode
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]

# Para produção: construir e servir via npm start ou outro server
# RUN npm run build
# CMD ["npm", "run", "start"]
