**Note that an access token and refresh token must be provided as parameters to all calls to the API. These can be obtained when logging in or registering; and are returned by the previously mentioned endpoints**

# URL for requests
- ```http://localhost:3000/```

# Endpoints

## Auth endpoints

### token
- Endpoint: ```auth/token``` -> ```http://localhost:3000/auth/token```
- Method Type: ```POST```
- Body Parameters: 
    - ```accessToken: string```
      > required
    - ```refreshToken: string```
      > required
    - ```providerToken: string```
    - ```providerRefreshToken: string```
- Example Request:
    - URL: ```http://localhost:3000/auth/token```
    - Body: ```{"accessToken":"randomAccessToken", "refreshToken":"randomRefreshToken", "providerToken":"spotify", "providerRefreshToken":"refreshSpotify"}```
___

#### search (by username)
- Endpoint: ```users/find/:username``` -> ```http://localhost:3000/users/find/:username```
- Method Type: ```GET```
- Parameters: 
    - ```:username: string```
- Example Request:
    - URL: ```http://localhost:3000/users/find/bob```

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
    - ```email: string```
    - ```username: string```
    - ```password: string```
- Example Request:
    - URL: ```http://localhost:3000/users/register```
    - Request body: ```{"email":"bob@nowhere.com", "username": "bob", "password":"thisisnotarealpassword"}```

