Each arrow points from a crate to a direct dependency. Dashed arrows mark optional dependencies, including those enabled by default. The graphs omit build and development dependencies.

Blue boxes identify Actix Web crates, green boxes identify Actix Net crates, and purple boxes identify Tokio crates.

## Web workspace

![Dependencies between Actix Web workspace members](https://raw.githubusercontent.com/wiki/actix/actix-web/graphs/web-only.svg)

## Net workspace

![Actix Net workspace members and their dependencies on tokio and tokio-util](https://raw.githubusercontent.com/wiki/actix/actix-web/graphs/net-only.svg)

## Web Focused

![Dependencies of the actix-web crate across both workspaces](https://raw.githubusercontent.com/wiki/actix/actix-web/graphs/web-focus.svg)

[Graph sources and rendering instructions](https://github.com/actix/actix-web/tree/main/docs/graphs)
