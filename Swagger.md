# How to use swagger with bearer token and all endpoints

## Login
POST to api/users/login`{"username":"test","password":"test"}`  
Returns `{"token":"<bearer-token>"}`  
Copy `<bearer-token>` value  
Press authenticate button at the top  
Paste token value like that: `Bearer <bearer-token>`  
Use all api while authenticated