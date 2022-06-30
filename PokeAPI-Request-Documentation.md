# POKEAPI

This page provides all information about Pokémon including information about Pokémon, their moves, abilities, types, egg groups and much, much more.

There are two ways to request all of information mentioned. Through **RESTful API** requests and a query language **GraphQL**.

For this app implementation, it is recommended to use **GraphQL** because of its flexibility and request-size when fetching data from POKEAPI. All we have to send are the parameters that are going to be needed and same as REST, there is no need to add headers.

## **Data request using GraphQL**
Based on the results, there are 898 Pokémon registered, although other pages have 950 in their registers.

All queries are HTTP POST requests and the results are formatted into JSON format and requires a special body. This body will contain all the information that is needed in fields.

Base url is [https://beta.pokeapi.co/graphql/v1beta](https://beta.pokeapi.co/graphql/v1beta)

## **Request for HomePage**
This query contains the basic information for main page.

```
query homePageQuery {
  species: pokemon_v2_pokemonspecies(order_by: {id: asc}) {
    id
    name
    generation: pokemon_v2_generation {
      id
      name
    }
    pokemon_details: pokemon_v2_pokemons(order_by: {id: asc}, limit: 1) {
      name
      height
      weight
      types: pokemon_v2_pokemontypes {
        type: pokemon_v2_type {
          id
          name
        }
      }
    }
  }
}




```
In this case we are setting a limit for the results because we are fetching all the available pokemon with complete information.

The result of this query is as follows:
```json
{
  "data": {
    "species": [
      {
        "id": 1,
        "name": "bulbasaur",
        "generation": {
          "id": 1,
          "name": "generation-i"
        },
        "pokemon_details": [
          {
            "name": "bulbasaur",
            "height": 7,
            "weight": 69,
            "types": [
              {
                "type": {
                  "id": 12,
                  "name": "grass"
                }
              },
              {
                "type": {
                  "id": 4,
                  "name": "poison"
                }
              }
            ]
          }
        ]
      }
    ]
  }
}
```
The image for the pokemon is retrieved from a URL that is 

```
"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/\(pokemonSpecie.id).png"
```