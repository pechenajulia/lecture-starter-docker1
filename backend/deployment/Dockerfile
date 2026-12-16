
FROM node:20-alpine

WORKDIR /app

# Копіюємо файли залежностей
COPY package*.json ./

# Встановлюємо залежності
RUN npm ci

# Копіюємо вихідний код
COPY . .

# Компілюємо TypeScript
RUN npm run build

# Видаляємо залежності для розробки
RUN npm prune --omit=dev

EXPOSE 4001

CMD ["npm", "run", "serve"]
