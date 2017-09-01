# Core concepts

## Principal
The **Principal** is the **security context** under which a code is executing. So It might be an authenticated Service, User or Group

```mermaid
graph LR
    Principal[<strong>Principal</strong>] --> CanBe(Can be)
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

# Example

Let say we are handling rights over a blog with the following fuctional requirements:

* Post states:
    * **Draft**: 
    ```mermaid
    graph LR
        Draft[Draft] -- publish --> Pub[Published]
        Pub -- unpublish --> Unpub[Unpublished]
        Unpub -- republish --> Pub

    ```

* Functional Roles:
    * **Blog Administrator**: has every rights (create/view/edit/delete)
    * **Blog Moderator**: has create/view/edit/publish/unpublish/republish rights on all blog posts
    * **Blog Writer**: has create rights, can view all posts but can only edit and publish his own posts. He can't republish
    * **Guest Writer**: has create rights, can view all published posts but can only edit his own posts
    * **Blog Reader**: has view rights on all published posts

## Rights

* `createPost` : Can create a new post
* `viewPost` : Can view a post
* `editPost`: Can edit a post
* `deletePost` : Can delete a post
* `publishPost` : Can transition a post from draft to published statePost
* `unpublishPost` : Can transition a post from published to unpublished state
* `republishPost` : Can transition a post from unpublished to published

## Scope model

```mermaid
graph TD
    Blog[Blog] --> Post
    Post["Post{id}"] --> PostDraft
    Post["Post{id}"] --> PostPublished
    Post["Post{id}"] --> PostUnPublished
    subgraph States
        PostDraft["Post{id}_Draft"]
        PostPublished["Post{id}_Published"]
        PostUnPublished["Post{id}_Unpublished"]

```

## Role Model

