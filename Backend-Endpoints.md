## Backend Endpoints

### URL for requests
- ```http://localhost:3000/```

#### search (by username)
- Endpoint: ```users/:username``` -> ```http://localhost:3000/users/:username```
- Method Type: ```GET```
- Parameters: 
    - ```:username: string```
- Example Request:
    - URL: ```http://localhost:3000/users/bob```

### Endpoints
#### login
- Endpoint: ```users/login``` -> ```http://localhost:3000/users/login```
- Method Type: ```POST```
- Parameters: 
    - ```username: string```
    - ```password: string```
- Example Request:
    - URL: ```http://localhost:3000/users/login```
    - Request body: ```{"username": "bob", "password":"thisisnotarealpassword"}```

#### register
- Endpoint: ```users/register``` -> ```http://localhost:3000/users/register```
- Method Type: ```POST```
- Parameters: 
    - ```username: string```
    - ```email: string```
    - ```password: string```
- Example Request:
    - URL: ```http://localhost:3000/users/register```
    - Request body: ```{"username": "bob", "email":"bob@nowhere.com", "password":"thisisnotarealpassword"}```

