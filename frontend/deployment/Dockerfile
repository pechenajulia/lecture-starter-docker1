
# Етап 1 — збірка Frontend
FROM node:20-alpine AS build

WORKDIR /app

# Копіюємо файли залежностей
COPY package*.json ./

# Встановлюємо залежності
RUN npm ci

# Копіюємо вихідний код
COPY . .

# Збираємо проєкт
RUN npm run build


# Етап 2 — запуск через Nginx
FROM nginx:1.22.1

# Копіюємо готові файли Frontend
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
