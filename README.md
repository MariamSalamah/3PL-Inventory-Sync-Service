# 3PL Inventory Sync Service

A learning project, inspired by inventory management in online retail, that keeps a shop's stock in step with an external warehouse (Third Party Logistics provider).

**Status:** in progress

## Content

* [Vision](#vision)
* [Functional Requirements](#functional-requirements)
* [Non Functional Requirements](#non-functional-requirements)
* [Constraints](#constraints)
* [Domain](#domain)
* [Actors](#actors)
* [Manage Stock](#manage-stock)
* [Conclusion](#conclusion)

## Vision

Give a shop accurate stock information and prevent it from selling items it does not have.

## Functional Requirements

* View the stock of a product
* Reserve items for an order
* Receive stock updates from the warehouse

## Non Functional Requirements

* Simultaneous orders must not oversell stock
* Duplicate or late updates must not corrupt stock
* The health of the service can be checked

## Constraints

* Java, Spring Boot, Maven and PostgreSQL
* The warehouse is simulated

## Domain

_Describe Product, Stock, Reservation and StockUpdate in your own words._

## Actors

* Shop system
* Warehouse system

## Manage Stock

### Use Case

```mermaid
flowchart LR
    Shop[Shop system] --> View([View stock])
    Shop --> Reserve([Reserve items])
    Warehouse[Warehouse system] --> Update([Send stock update])
```

### Database Model

_Add a Mermaid erDiagram. Which field stops an update being applied twice?_

### Flowchart

_Draw how a reservation works. What happens when stock is too low?_

### Sequence Diagram

_Draw a warehouse update from sender to database, including a duplicate._

### Pseudocode

_Write the reservation and update rules before coding them._

## How to Run

_Add steps once the app runs._

## Conclusion

_Write this when you finish: What works? What was hardest? What would you improve?_
