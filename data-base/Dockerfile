FROM mysql:8.0
ENV MYSQL_ROOT_PASSWORD=ExpenseApp@123
RUN echo "hello data-base ready"
COPY script/*.sql /docker-entrypoint-initdb.d 
EXPOSE 3306

