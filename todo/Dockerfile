FROM node:current-alpine3.22
WORKDIR /app
COPY ./code/package*.json ./ 
RUN npm install
# COPY ./code .
EXPOSE 1200
CMD ["npm", "run", "dev"]

# installs
# RUN apt update && apt update
# RUN apt install -y default-mysql-client nano
