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
query finalQuery {
  pokemon_v2_pokemon(limit: 898) {
    id
    name
    pokemon_v2_pokemontypes {
      pokemon_v2_type {
        id
        name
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
    "pokemon_v2_pokemon": [
      {
        "id": 891,
        "name": "kubfu",
        "pokemon_v2_pokemontypes": [
          {
            "pokemon_v2_type": {
              "id": 2,
              "name": "fighting"
            }
          }
        ]
      }
    ]
  }
}
```

### **Request for pagination**
If pagination is required, we should add two fields so we can specify the number of items displayed per request and the item number from where the request is going to start. These fields are:

- limit: number of items
- offset: starter item number

The final query will look like this:
```
query finalQueryForPagination {
  pokemon_v2_pokemon(limit: 20, offset: 0, order_by: {id: asc}, where: {id: {_lte: 898}}) {
    id
    name
    pokemon_v2_pokemontypes {
      pokemon_v2_type {
        id
        name
      }
    }
  }
}
```
In this case there is also a *where* condition that fetch all the pokemon less than/equal to 898 that is the last pokemon with available information. Also the result of this query will be same as the previous request.

## **Requests for advanced filters**
