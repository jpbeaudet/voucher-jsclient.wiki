#Voucher jsclient in node.js
A default js client to develop and beta use the voucher-api

## Description :
Description goes here

## TODOS: 
* Setup voucher api collection for mongoDB
* log or register(if non-existant-user) the voucher-client on FB login response and load user object( or only register voucher page client to get token and then permit the app to fetch from voucher-api) 
    For further users thanthe voucher app there will be a special login that only permits .get methods and calculates the     counters(nb of uses ect..)
** Show only the friends who you still can vouch for in friends
** Show how many voucher you have done and how many you have left
* Built the voucher-api base CRUD ( create, read,update,delete)
** build the .get (read) .add(create) first(because we need to connect to the api at sync)
** then update and delete(delete should not be available unless a client expressivly ask to be earsed from voucher-api db