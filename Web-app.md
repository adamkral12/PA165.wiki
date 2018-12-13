# Starting web app
mvn clean install && cd Secret-agency-web && mvn spring-boot:run

application runs on http://localhost:8080/pa165/

## Authentication
There are 3 predefined users (agents) now. Their credentials and roles are the following:
<table>
  <thead>
    <tr><th>CodeName</th><th>Password</th><th>Role</th></tr>
  </thead>
  <tbody>
    <tr><td>Bures</td><td>nikdyNeodstoupim</td><td>Admin</td></tr>
    <tr><td>007</td><td>Shaken,notStirred</td><td>User</td></tr>
    <tr><td>Ovar</td><td>putin</td><td>User</td></tr>
  </tbody>
</table>

## Login
curl -X POST -F 'username=Bures' -F 'password=nikdyNeodstoupim' http://localhost:8080/pa165/login

# Development
## Starting frontend
cd Secret-agency-web/src/main/react/secret-agency && npm install && npm run start

the app should start on http://localhost:3000/

## Before you push, you need to build the app (if we don't figure out how to do it automaticly)
npm run build

# Testing REST