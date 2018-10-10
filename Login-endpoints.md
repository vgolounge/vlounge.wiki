# Login

* [Setup](#setup)
* [Login](#login)
* [Logout](#logout)

## Setup  

1. Create new OAuth client.  
Docs - https://docs.opskins.com/public/en.html#IOAuth_CreateClient_v1  
`redirect_uri` - should be `https://example.com/login` with your domain  
2. Add your `secret` and `client_id` from response into `.env` file


## Login
Put user data into session.  

`GET /login` 

#### Input Descriptions

| Parameter | Type        | Required | Description          |
| :-------- | :---------- | :------: | :------------------- |
| code      | string (16) | -        | OPSkins Access code  |
| state     | string (16) | -        | Random string        |
 
##### Output Descriptions
Redirect to OPSkins OAuth.  
OPSkins returns `code` and `state`, then redirect to Home page

&nbsp;  

---

## Logout
Removes user data from session.  

`GET /logout`

#### Input Descriptions

None.

#### Output Descriptions

Redirect to Home page. 

&nbsp;  

---
