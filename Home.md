# Using the Pokedex API
***API requires an authenticated user to access any data***

## Register a new user
* URL: /api/register
* Request Type: POST
* Parameters: name, email, password, password_confirmation
* Response: Bearer Token
<img width="982" alt="screen shot 2019-02-07 at 14 32 12" src="https://user-images.githubusercontent.com/35344667/52394476-6e6c9d00-2ae5-11e9-922c-db10913b0179.png">

## Sign in as existing user
* URL: api/login
* Request Type: POST
* Parameters: email, password
* Response: Bearer Token
<img width="982" alt="screen shot 2019-02-07 at 14 35 00" src="https://user-images.githubusercontent.com/35344667/52394539-94923d00-2ae5-11e9-9a8b-69aa4ce600ee.png">

## See User's Captured Pokemon
* URL: api/trainer
* Request Type: GET
* Response: Array of all Pokemon trainer has marked as captured

# Pokemon Data
* URL: api/pokemon
* Request Type: GET
* Authorization: Bearer Token
* Response: Paginated List of Pokemon
<img width="983" alt="screen shot 2019-02-07 at 14 37 17" src="https://user-images.githubusercontent.com/35344667/52394643-e6d35e00-2ae5-11e9-8767-ba3922ffee54.png">

## Individual Pokemon
* URL: api/pokemon/{id}
* URL: api/pokemon/{name}
* Request Type: GET
* Response: Single Pokemon
- Accepts a numeric id, or a string name of the Pokemon

## Strong Attack Pokemon
* URL: api/pokemon/attackers
* Request Type: GET
* Response: Attackers with over 100 Attack

## Strong Defense Pokemon
* URL: api/pokemon/{id}
* Request Type: GET
* Response: Defenders with over 100 Defense

## Mark Pokemon Captured
* URL: api/pokemon/{id}/captured
* URL: api/pokemon/{name}/captured
* Request Type: POST
* Response: Confirmation message
- Accepts a numeric id, or a string name of the Pokemon
- A Pokemon can only be marked as captured once. If a trainer attempts to mark a Pokemon captured again they will be given the date on which they originally marked it captured.

# Pokemon Types
* URL: api/types
* Request Type: GET
* Authorization: Bearer Token
* Response: Array of Types

## Individual Pokemon Types
* URL: api/types/{id}
* URL: api/types/{name}
* Response: Array of all Pokemon belonging to given type
- Accepts a numeric id, or a string name of the Type

# Pokemon Abilities
* URL: api/abilities
* Request Type: GET
* Authorization: Bearer Token
* Response: Array of Abilities

## Individual Pokemon Abilities
* URL: api/abilities/{id}
* URL: api/abilities/{name}
* Response: Array of all Pokemon that have given ability
- Accepts a numeric id, or a string name of the Ability (hyphenated)

# Pokemon Genus
* URL: api/genus
* Request Type: GET
* Authorization: Bearer Token
* Response: Array of Genus

## Individual Pokemon Genus
* URL: api/types/{id}
* Response: Array of all Pokemon belonging to given genus
- Only accepts numeric id

## Pokemon Battles
***See Battle page for information on mechanics***
* URL: api/pokemon/battle
* Request Type: POST
* Parameters: attacker, defender
* Response: attacker, defender, attacker win probability
- Accepts pokedex number or string name for attacker and defender
<img width="981" alt="screen shot 2019-02-07 at 14 46 48" src="https://user-images.githubusercontent.com/35344667/52394952-39f9e080-2ae7-11e9-8b84-967088c690fd.png">

