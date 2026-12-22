<div align="center">

# ToDoQL

**A small, complete GraphQL API for .NET on HotChocolate: queries with filtering and sorting, mutations, real-time subscriptions over WebSockets, and a schema you can explore in GraphQL Voyager.**

[![Build](https://github.com/dipjyotisikder/hotchocolate-graphql-dotnet-demo/actions/workflows/dotnet.yml/badge.svg)](https://github.com/dipjyotisikder/hotchocolate-graphql-dotnet-demo/actions/workflows/dotnet.yml)
[![.NET 6](https://img.shields.io/badge/.NET-6-512BD4)](https://dotnet.microsoft.com)
[![HotChocolate 13](https://img.shields.io/badge/HotChocolate-13-e535ab)](https://chillicream.com/docs/hotchocolate)
[![EF Core + SQLite](https://img.shields.io/badge/EF%20Core-SQLite-0f766e)](https://learn.microsoft.com/ef/core/providers/sqlite/)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e)](LICENSE)

[Features](#features) · [Quick start](#quick-start) · [Try it](#try-it) · [Project structure](#project-structure) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

</div>

---

## Why this project

Most GraphQL samples for .NET stop at a single "hello world" query. ToDoQL is a to-do API small enough to read in one sitting, yet it covers what a real GraphQL backend needs: typed queries over EF Core with filtering and sorting, mutations that publish events, and subscriptions that push those events to clients the moment they happen.

Use it as a starter: click **Use this template** to get your own copy.

## Features

- **Queries** for item lists and items, with HotChocolate's `[UseFiltering]` and `[UseSorting]` on every field.
- **Mutations** `addItem` and `addItemList`, which save to SQLite and then publish an event.
- **Subscriptions** `onItemCreated` and `onItemListCreated`, delivered over WebSockets through in-memory topics.
- **Resolvers with EF Core**: an `ObjectType<Item>` resolves each item's parent list through a `DbContext` from `IDbContextFactory`.
- **GraphQL Voyager** at `/graphql-ui` to see the schema as an interactive graph.
- **REST alongside GraphQL**: the same data through controllers, documented with Swagger.
- **Zero setup database**: SQLite is created and migrated on first run.
- **Postman collection** in `ToDoQL/Postman Collections` with ready-made requests.

## Quick start

Requires the [.NET 6 SDK](https://dotnet.microsoft.com/download) or later.

```bash
git clone https://github.com/dipjyotisikder/hotchocolate-graphql-dotnet-demo.git
cd hotchocolate-graphql-dotnet-demo
dotnet run --project ToDoQL
```

The first run creates `app.db` and applies the migrations. Then open:

| What | URL |
|---|---|
| GraphQL IDE (Banana Cake Pop) | https://localhost:7097/graphql |
| GraphQL Voyager | https://localhost:7097/graphql-ui |
| Swagger UI (REST) | https://localhost:7097/swagger |

## Try it

Create a list, then an item in it:

```graphql
mutation {
  addItemList(input: { name: "Groceries" }) {
    id
    name
  }
}
```

```graphql
mutation {
  addItem(input: { title: "Milk", description: "2 liters", isDone: false, listId: 1 }) {
    id
    title
    isDone
  }
}
```

Fetch lists with their items:

```graphql
query {
  itemLists {
    id
    name
    items {
      id
      title
      isDone
    }
  }
}
```

Filter and sort:

```graphql
query {
  items(where: { isDone: { eq: false } }, order: { title: ASC }) {
    id
    title
  }
}
```

Watch new items arrive in real time. Run this in one tab, then run `addItem` in another:

```graphql
subscription {
  onItemCreated {
    id
    title
    isDone
  }
}
```

## Project structure

```text
ToDoQL
├── Controllers/            REST endpoints for items and lists
├── Data/AppDbContext.cs    EF Core context (SQLite)
├── GraphQL/
│   ├── Query.cs            queries with filtering and sorting
│   ├── Mutation.cs         addItem, addItemList (publish events)
│   ├── Subscription.cs     onItemCreated, onItemListCreated
│   ├── Items/              ItemType, input and response records
│   └── ItemLists/          ItemListsType, input and response records
├── Migrations/             EF Core migrations
├── Models/                 Item, ItemList entities
└── Program.cs              services, GraphQL server, Voyager, migrations on start
```

## Useful links

- [HotChocolate documentation](https://chillicream.com/docs/hotchocolate)
- [GraphQL Voyager](https://github.com/graphql-kit/graphql-voyager)
- [EF Core with SQLite](https://learn.microsoft.com/ef/core/providers/sqlite/)

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © Dipjyoti Sikder
