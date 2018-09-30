Шакал API
=========
Схема API для игры Шакал

**Version:** 1.0.0

**Contact information:**  
yaroslavperf@gmail.com  

### /auth
---
##### ***POST***
**Summary:** authorizes user and return token

**Description:** authorize user using credentials and return JWT

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| email | query | email address of user | Yes | string |
| password | query | user's password | Yes | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | generated user token |
| 400 | bad reuqest |
| 401 | bad user credentials |

### /register
---
##### ***POST***
**Summary:** registers user and return token

**Description:** register user using credentials and return JWT

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| email | query | email address of user | Yes | string |
| username | query | username of user | Yes | string |
| firstname | query | first name of user | No | string |
| lastname | query | last name of user | No | string |
| password | query | user's password | Yes | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | generated user token |
| 400 | bad reuqest |
| 409 | error during registering user |

### /logout
---
##### ***GET***
**Summary:** logs out user

**Description:** log out user

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | successfully logouted |
| 400 | bad reuqest |

**Security**

| Security Schema | Scopes |
| --- | --- |
| signature | |
| header.payload | |

### /user
---
##### ***GET***
**Summary:** returns information about current user

**Description:** get information about user

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | successfull result |
| 400 | bad reuqest |
| 401 | unauthorized |

**Security**

| Security Schema | Scopes |
| --- | --- |
| signature | |
| header.payload | |

##### ***PUT***
**Summary:** update information about current user

**Description:** update information about user

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| firstname | query | user's first name | No | string |
| lastname | query | user's last name | No | string |
| password | query | user's new password | No | string |
| oldpassword | query | user's old password (required if new password passed) | No | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | successfull result |
| 400 | bad reuqest |
| 401 | unauthorized |

**Security**

| Security Schema | Scopes |
| --- | --- |
| signature | |
| header.payload | |

### /user/avatar
---
##### ***POST***
**Summary:** update user's avatar

**Description:** update user's avatar

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | successfull result |
| 400 | bad reuqest |
| 401 | unauthorized |

**Security**

| Security Schema | Scopes |
| --- | --- |
| signature | |
| header.payload | |

### /leaderboard
---
##### ***GET***
**Summary:** returns leaderboard list for specific page

**Description:** get leaderboard

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| page | query | page of leaderboard | Yes | integer |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | successfull result |
| 401 | unauthorized |

**Security**

| Security Schema | Scopes |
| --- | --- |
| signature | |
| header.payload | |
