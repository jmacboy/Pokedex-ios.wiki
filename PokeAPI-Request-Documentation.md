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

## **Configuring Swift Project**

For the queries with GraphQL we are going to need Apollo Package installed in the project. For this purpose, the required library link is: 
```
https://github.com/apollographql/apollo-ios
```

![image](https://user-images.githubusercontent.com/26168855/176915911-6b24ebdf-3347-4431-a33c-ca9e11a91c98.png)

And select Apollo

![image](https://user-images.githubusercontent.com/26168855/176916059-0e62c49c-7015-4519-b4d3-13f34588f125.png)

Apollo Package offers a code generation tool. Using this tool Apollo will automatically generate the structure for the response using as a base a *schema.json* file that contains the GraphQL schema from the target that will be performed using a script inside the project. If you want to get the schema, please follow [this link](https://www.apollographql.com/docs/ios/downloading-schema/). 

The next step for getting the generated file is to have a file with a *.graphql* extension, the file has to be inside the current project. This file will help the tool generate the necessary structure for the class that we will be using. The content of the file are all of the queries that we are going to use.

For the code generation process, there is a step-by-step tutorial on [Apollo Website](https://www.apollographql.com/docs/ios/installation/#5-add-a-code-generation-build-step). This generated file is what we are going to use in order to make the request using Apollo.

*Note: the .graphql and the generated file is always required even if we don't use the code generation tool. It is not necessary to use the code generation tool within the project, it is possible to copy the file from a different project*

### **Sending GraphQL Requests using Apollo**

First, we will create a network manager that has a *shared* singleton and the *ApolloClient* with the destination URL

```swift
import Foundation
import Apollo

class NetworkManager {
  static let shared = NetworkManager()
  lazy var apollo = ApolloClient(url: URL(string: "https://beta.pokeapi.co/graphql/v1beta")!)
}
```

And to call the request using the query, we have to use the generated file using the *fetch* method from ApolloClient

```swift
NetworkManager.shared.apollo.fetch(query: HomePageQuery()) { data in
    switch data {
    case .success(let graphResult):
      // handle result
      DispatchQueue.main.async {
        completion(.success(graphResult))
      }
    case .failure(let error):
      // handle error
      DispatchQueue.main.async {
          completion(.failure(error))
      }
    }
}
```
*Note: the graphResult contains the result with the fields showed in [this section](#Request-for-HomePage)*


