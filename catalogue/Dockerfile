FROM node:20.20.2-alpine3.22 AS builder
WORKDIR /app
COPY package.json .
COPY *.js .
RUN npm install

FROM node:20.20.2-alpine3.22
WORKDIR /app
COPY --from=builder /app /app
ENV MONGO_URL="mongodb://mongodb:27017/catalogue" \
    MONGO="true"
EXPOSE 8080
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
RUN chown -R roboshop:roboshop /app
USER roboshop
CMD ["node", "server.js"]
