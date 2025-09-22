# Imagem base do Node.js LTS (Long Term Support) em versão Alpine.
FROM node:lts-alpine

# Define o diretório de trabalho.
WORKDIR /app

# Copia os arquivos de configuração.
COPY package*.json ./

# Instala as dependências.
RUN npm install

# Copia o restante dos arquivos do projeto.
COPY . .

# Define o comando para iniciar o servidor NestJS.
CMD ["npm", "run", "start:dev"]