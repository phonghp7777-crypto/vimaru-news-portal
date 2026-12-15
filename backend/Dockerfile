
FROM node:20-alpine

WORKDIR /app

# Cài đặt các thư viện cần thiết
COPY package*.json ./
RUN npm ci --omit=dev

# Sao chép mã nguồn và dữ liệu
COPY src ./src
COPY data ./data

# Thư mục dữ liệu được mount từ máy host
ENV PORT=4000
ENV DATA_DIR=/app/data

EXPOSE 4000

CMD ["npm", "start"]
