FROM mysql:8.0

# 设置环境变量
ENV MYSQL_ROOT_PASSWORD=root123456
ENV MYSQL_DATABASE=class_manage
ENV MYSQL_USER=classmanage
ENV MYSQL_PASSWORD=classmanage123
ENV TZ=Asia/Shanghai

# 复制初始化SQL脚本
COPY init/init.sql /docker-entrypoint-initdb.d/

# 暴露端口
EXPOSE 3306
