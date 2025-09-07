# Getting started

## Definitions

Let's start by defining some terms you're likely to see thrown around in the context of writing an app connected to the Bitcraft backend.

### Reducers

You can think of reducers like stored procedures in other database systems. They are functions you call to modify data.

> [!CAUTION]
> Do not call reducers. This will likely get you banned.

### Subscriptions

When a reducer changes data, that change needs to be broadcast to anyone interested in that data. Subscriptions are how your app tells SpacetimeDB what data you're interested in receiving.

### Bindings

SpacetimeDB exposes an endpoint that you can call to retrieve the database schema. They also provide a CLI tool that can generate `bindings` from that schema. This is effectively an SDK that allows you to deal with tables/reducers and the connection in a more abstract way.

### sats-json

This is a representation of SATS (a custom data format used by SpacetimeDB) in JSON. If you are using bindings, you do not have to care about this.

## Generating bindings

## Authentication

## Hello, Bitcraft!