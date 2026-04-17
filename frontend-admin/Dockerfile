# 构建阶段 - 使用跨平台镜像支持 ARM 和 X86
FROM node:20-alpine AS builder
WORKDIR /app

# 复制依赖文件
COPY package*.json ./

# 安装依赖
RUN npm install

# 复制源代码
COPY . .

# 构建
RUN npm run build

# 运行阶段 - 使用跨平台 nginx 镜像
FROM nginx:alpine
WORKDIR /usr/share/nginx/html

# 删除默认配置
RUN rm -rf ./*

# 复制构建产物
COPY --from=builder /app/dist .

# 复制 nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 暴露端口
EXPOSE 80

# 启动 nginx
CMD ["nginx", "-g", "daemon off;"]
