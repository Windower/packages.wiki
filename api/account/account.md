This library provides data and events related to account information.

```lua
local account = require('account')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `account` in the `manifest.xml` file for your package:
> ```xml
> <dependency>account</dependency>
> ```

## Tables
The `account` table has the following entries:
* [account.login](#accountlogin) : An event that triggers when logging in.
* [account.logout](#accountlogout) : An event that triggers when logging out.
* [account.logged_in](#accountlogged_in-boolean) : Boolean that specifies whether the user is currently logged into an account.
* [account.name](#accountname-string) : The name of the current account.
* [account.server](#accountserver-integer) : The server ID of the current account.
* [account.server_name](#accountserver_name-string) : The server name of the current account.
* [account.id](#accountid-integer) : The id of the current account.

---

<br/>

## account.login
This event is triggered when logging into a FFXI character

### Definition
```ts
account.login : event
```

### Event Parameters

This event does not receive any parameters.

<br/><br/>

## account.logout
This event is triggered when logging out of a FFXI character

### Definition
```ts
account.logout : event
```

### Event Parameters

This event does not receive any parameters.

<br/><br/>

## Data Entries

#### `account.logged_in` *boolean*
Whether or not the player is currently logged in.

<br/>

#### `account.name` *string*
The name of the currently logged in character.

<br/>

#### `account.id` *integer*
The ID of the currently logged in character.

<br/>

#### `account.server` *integer*
The ID of the server currently logged in to.

<br/>

#### `account.server_name` *string*
The name of the server currently logged in to. `nil` if the server is unknown.
