
# Giai đoạn 1: Build React bằng Vite
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Các URL này được nhúng vào mã frontend lúc build
ARG VITE_API_BASE_URL=http://localhost:4000/api
ARG VITE_AUTH_BASE_URL=http://localhost:5000/api

ENV VITE_API_BASE_URL=$VITE_API_BASE_URL
ENV VITE_AUTH_BASE_URL=$VITE_AUTH_BASE_URL

RUN npm run build

# Giai đoạn 2: Phục vụ website bằng Nginx
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
