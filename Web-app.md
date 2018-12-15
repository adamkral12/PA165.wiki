# Starting web app
`mvn clean install && cd Secret-agency-web && mvn spring-boot:run`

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
you need to login to get the session cookie

`curl -X POST -F 'username=Bures' -F 'password=nikdyNeodstoupim' -D  - http://localhost:8080/pa165/login --silent | grep "Set-Cookie: JSESSIONID"`

this should output something like `Set-Cookie: JSESSIONID=E95FD245A71BDEFAE0E9A269452557F5; Path=/pa165; HttpOnly`

part `JSESSIONID=E95FD245A71BDEFAE0E9A269452557F5; Path=/pa165; HttpOnly` will be referenced as `{COOKIE_VALUE}` in the rest of curl commands

# Testing REST
You need to obtain JSESSIONID to test Rest api. How to do it is described in previous section.

## Departments
### get all departments
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/`

### get department by id
`curl  --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/1`

### create department
`curl --cookie "{COOKIE_VALUE}" -X POST -i -H "Content-Type: application/json" --data \
     '{ "city": "Ostrava", "country": "Czech Republic","longitude": 123213.32,"latitude": 123.231,"specialization": "ASSASSINATION"}'\
     http://localhost:8080/pa165/rest/departments/`

### update department specialization
`curl --cookie "{COOKIE_VALUE}" -X PUT -i -H "Content-Type: application/json" --data \
     '{ "departmentId":1 ,"specialization": "ASSASSINATION"}'\
     http://localhost:8080/pa165/rest/departments/specializations/`

### get all specializations
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/specializations`

### get departments by specialization
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/specialization/ASSASSINATION`

### get departments by city
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/city/Prague`

### get departments by country
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/country/Czech%20Republic`

### get departments by area
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/departments/area/50.08804/14.4207/20`

## Reports
1. Get all reports <br>
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/reports/`

2. Get report by id <br>
`curl --cookie "{COOKIE_VALUE}" -i -X GET http://localhost:8080/pa165/rest/reports/report/{id}`

3. Create report <br>
`curl --cookie "{COOKIE_VALUE}" -X POST -i -H "Content-Type: application/json" --data \
     '{ "text": "This message was never written before", "missionResult": "FAILED","agentId": 1,"missionId": 1}'\
     http://localhost:8080/pa165/rest/reports/`

4. Update report's text <br>
`curl --cookie "{COOKIE_VALUE}" -X PUT -i -H "Content-Type: application/json" --data \
     '{ "id": 1, "text": "The report I made before was full of bullshit"}'\
     http://localhost:8080/pa165/rest/reports/report/{id}`

# Development
## Starting frontend
cd Secret-agency-web/src/main/react/secret-agency && npm install && npm run start

the app should start on http://localhost:3000/

## Before you push, you need to build the app (if we don't figure out how to do it automaticly)
npm run build