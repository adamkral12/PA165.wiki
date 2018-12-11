# Starting web app
mvn clean install && cd Secret-agency-web && mvn spring-boot:run

application runs on http://localhost:8080/pa165/

# Development
## Starting frontend
cd Secret-agency-web/src/main/react/secret-agency && npm install && npm run start

the app should start on http://localhost:3000/

## Before you push, you need to build the app (if we don't figure out how to do it automaticly)
npm run build

# Testing REST