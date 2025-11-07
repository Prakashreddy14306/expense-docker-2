FROM node:20
WORKDIR /app
COPY package*.json .
COPY *.js .
ENV DB_HOST=mysql
RUN npm install
EXPOSE 3000
CMD ["node", "index.js"]

