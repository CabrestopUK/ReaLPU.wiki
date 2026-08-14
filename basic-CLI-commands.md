[cli is contained in main.cpp]

## q
quits the program, no other arguments 

## n {account name}
creates a new account
{account name} - the name of the newly created account

## r {account name}
removes an already created account
{account name} - the account to be removed

## p {type} {account name} {value}
makes a payment to or from an account
{type} -> i to pay into the account  -> o to pay out of the account
{account name} - the account subject to the payment
{value} - the value of money to be paid

## t {amount} {paying account} {recieving account}
transfers from one account to another
{amount} - the value of money to be transferred
{paying account} - the account to be paid from
{receiving account} - the account to be paid to

## s {account name}
show an account's info
{account name} - the account to be shown

## d
display all accounts and their balances, no other arguments

## o {file_name}
save workspace to a file, for later use
{file_name} - the file name or directory the intended file to be saved to is

## i {file_name}
load workspace from a file
{file_name} - the file name or directory the intended file to be loaded from is