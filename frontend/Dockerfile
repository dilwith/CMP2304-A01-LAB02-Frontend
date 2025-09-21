# Estágio 1: Imagem base para desenvolvimento
FROM node:lts-alpine

# Define o diretório de trabalho dentro do contêiner
WORKDIR /usr/src/app

# Copia os arquivos de dependência primeiro para aproveitar o cache do Docker
COPY package*.json ./

# Instala as dependências
RUN npm install

# Copia o restante do código da aplicação
COPY . .

# Expõe a porta padrão do Vite
EXPOSE 5173

# Comando para iniciar o servidor de desenvolvimento do Vite
# O host 0.0.0.0 é necessário para expor a aplicação fora do contêiner
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]