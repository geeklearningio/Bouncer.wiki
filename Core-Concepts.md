# Core concepts

## Principal
The **Principal** is the **security context** under which a code is executing. So It might be an authenticated Service, User or Group

```mermaid
graph LR
    PrincipalUser[<strong>User</strong>] --> CanBe(Can be)
    CanBe --> App[<strong>Service</strong>]
    CanBe --> User[<strong>User</strong>]
    CanBe --> Group[<strong>Group</strong>]
```

## Role

A role is a set of **Rights**.

## Scope

A **scope** is a named **perimeter** upon which we will give authorizations. 

Scope might have parent child relation with other scopes.

Note that Scope names must be globally unique, so naming strategy is of essence.

```mermaid
graph LR
    Scope[<strong>Scope</strong>] --> CanBe(Can be)
    CanBe --> Functional["<strong>Functional</strong> such as: <br/>
    * MyApplication,<br/>
    * MyFeatureA, <br/>
    * MyFeatureB"]
    CanBe --> Resource["<strong>A Resource</strong>"]
    CanBe --> State[<strong>State</strong>]
    Resource --> Combination[A combination of both]
    State --> Combination
```

## Authorization

An Authorization is the attribution of a Role to a Principal on a Scope. 

If a Scope has child scopes, the Authorization will automatically apply to them.

```mermaid
graph TD
    Authorization{Authorization} ==> Role
    Authorization ==> Principal
    Authorization ==> Scope
    Role ==> Right
```

## Example
Let say we are handling rights over a blog with the following requirements:

* Roles:
    * Administrator: has every right