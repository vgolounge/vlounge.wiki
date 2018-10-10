# Admin dashboard

* [Access](#access)
* [Dashboard](#dashboard)
* [Inventory](#inventory)
* [Users](#users)
* [Settings](#settings)
* [Matches list](#matches-list)
* [Bet templates](#bet-templates)
* [Deposits](#deposits)
* [Withdraws](#withdraws)

## Access
User should have admin rights to access Admin dashboard (`is_admin` column inside [`users` table](Database#users))  
Also access could be granted inside [Users page](#users) by another admin

## Dashboard
`/dashboard` - Home page  
Contains basic stats data 
## Inventory
`/dashboard/inventory`  
Contains information about items thats available in Skins Store.
## Users
`/dashboard/users`  
List of all users.  
Allows to manage users credits and admin rights.
## Settings
`/dashboard/settings`  
Allows to change website settings.  
*Not a single setting is active for this moment*

## Matches list
`/dashboard/matches`  
List of all matches.  
Allows to hide and cancel particular match.
## Bet templates
`/dashboard/bet-templates`  
Allows to update and create [bet templates](Database#bet_templates) for additional bet types

## Deposits
`/dashboard/deposits`  
History of deposit transactions
## Withdraws
`/dashboard/withdraws`  
History of withdraw transactions