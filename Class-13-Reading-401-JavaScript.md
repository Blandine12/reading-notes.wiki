# # ## # #  Bearer Authorization


## 1. When is Basic Authorization used vs. Bearer Authorization?

Basic Authorization is used when the user enters their username+password. 
Bearer Authentication is used after the initial Basic by supplying the bearer token.

## 2. What does the JSON Web Token package do?

JWT creates a Token to be used so the user do not have to enter username and pasword

## 3. What considerations should we make when creating and storing a SECRET?

The secret should be secret to the only users, it should be place in the .env file.