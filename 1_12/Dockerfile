FROM ubuntu:22.04

EXPOSE 5001

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y ca-certificates libstdc++6

COPY --from=node:16.20.2-bullseye /usr/local/ /usr/local/

RUN node -v && npm -v

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

RUN npm install -g serve@14.2.4

CMD ["serve", "-s", "-l", "5001", "build"]