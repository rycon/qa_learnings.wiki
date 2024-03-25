GraphQL has been around for several years at this point, and looks to be gaining ground on a lot of projects. I first started using it in 2020 on a contract, and I found it quite intuitive to use and test.

# What is GraphQL
Much like REST, GQL is used to fetch data from a database. GQL can make a single call to fetch specific data, unlike REST. With REST you call the endpoint, possibly with some parameters, and it always returns the same data fields, even if you don't need that data. Another advantage is that the GraphQL resolver has a link to the schema documentation. Tools like [Insomnia](https://insomnia.rest/) can display the full documentation of the resolver, as well as do error checking as you write your query or mutation bodies.

Another thing I like about GQL is the variables. You can build out a general structure for your request, and then pass in variables.

# Testing and Automation
Test maintenance is much easier to perform with GQL. This is due to having less endpoints/resolvers due to specifying the data we want to return, so when a new data field is added, the existing tests won't break as that data is omitted. Plus, using variables allows maintenance at the test data level and not at the call level.

# Call Types
GraphQL calls are split between Queries, Mutations, and Subscriptions. Queries are used to query (get) data, mutations will perform some level of data manipulation, such as add, update, etc. Subscriptions are "long-lasting" operations where the data can change overtime. 

## Queries
When you construct a query, you can use several "endpoints" together to custom the data you wish to return. If we use the SpaceX resolver as an example, you can fetch the rocket name from the rocket query, the launch pad name from the launch query, and have only that data in the response. The power here is to mix and match between.

Example 1 - Simple Query

```graphql
query Film($filmId: ID) {
  film(id: $filmId) {
    title
  }
}
"variables":{"filmId":"ZmlsbXM6MQ=="}

Response:
{
  "data": {
    "film": {
      "title": "A New Hope"
    }
  }
}
```

Example 2 - Multiple Data points
```graphql
query Film($filmId: ID, $personId: ID) {
  film(id: $filmId) {
    title
  }
  person(id: $personId) {
    name
  }
}

"variables":{"filmId":"ZmlsbXM6MQ==",
  "personId": "cGVvcGxlOjE"
}

Response:
{
  "data": {
    "film": {
      "title": "A New Hope"
    },
    "person": {
      "name": "Luke Skywalker"
    }
  }
}
```


## Mutations

## Subscriptions

# Breaking Updates
One of the advantages in REST is creating a new version of an endpoint when breaking changes are made. GraphQL doesn't do version. Instead you would flag a field as deprecated. 