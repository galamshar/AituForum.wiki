## Routes
**Struct**:  
`method` `route` `need_token` 
### Auth:
`/api/auth`  
* `POST` `/sign-in` `false` Request for login, returns token
> ```text
> Form body: 
>   login: string,  
>   password: string  
> ```
* `POST` `/register` `false` Request for register, returns token
> ```text
> Form body: 
>   login: string,  
>   password: string  
> ```

* `GET` `/logout` `true` Request for logout, removes token

***

### Account
`api/accounts`  
* `GET` `/profile` `true` Returns account by account id
> ```text
> Params:  
>   accountId : long
> ```
* `GET` `/posts` `true` Returns account posts by account id
> ```text
> Params:  
>   accountId : long
>   pageNumber : int
>   pageSize : int
> ```
* `GET` `/topics` `true` Returns account topics by account id
> ```text
> Params:  
>   accountId : long
>   pageNumber : int
>   pageSize : int
> ```