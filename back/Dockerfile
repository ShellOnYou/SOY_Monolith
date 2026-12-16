
FROM node:20

WORKDIR /usr/src/app

# python3 + /usr/bin/python alias (utilisé par python-shell); psycopg2 n'est pas utilisé par le code
RUN set -x && apt-get update && apt-get install -y python3 python-is-python3


COPY package.json package.json
COPY package-lock.json package-lock.json


RUN npm install

COPY . .

EXPOSE 5001

# Command to run the app when the container starts
CMD [ "node", "index.js" ]
