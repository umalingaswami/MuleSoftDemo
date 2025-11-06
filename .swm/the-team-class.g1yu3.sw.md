---
title: The Team class
---
This document will cover the class Team in the codebase. We will cover:

1. What is Team
2. Variables and functions

# What is Team

The Team class represents a soccer team entity within the application. It is used to encapsulate the key attributes of a team such as its identifier, name, home city, stadium, and the number of matches played. This class serves as a data model for responses in the leagues API, facilitating serialization and deserialization of team data in JSON and XML formats.

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="31">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="31:5:5" line-data="    public String getId() {">`getId`</SwmToken> is a getter method that returns the unique identifier of the team. It is annotated to be included in JSON and XML serialization with the namespace "<http://mulesoft.com/schemas/soccer>" and is marked as required in the XML representation.

```java
    public String getId() {
        return id;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="35">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="35:5:5" line-data="    public void setId(String id) {">`setId`</SwmToken> is a setter method that assigns a unique identifier to the team. It takes a String parameter and sets the private field <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="35:9:9" line-data="    public void setId(String id) {">`id`</SwmToken> accordingly.

```java
    public void setId(String id) {
        this.id = id;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="41">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="41:5:5" line-data="    public String getName() {">`getName`</SwmToken> is a getter method that returns the name of the team. It is annotated for JSON and XML serialization with the same namespace and is required in the XML schema.

```java
    public String getName() {
        return name;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="45">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="45:5:5" line-data="    public void setName(String name) {">`setName`</SwmToken> is a setter method that sets the name of the team. It accepts a String parameter and updates the private field <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="45:9:9" line-data="    public void setName(String name) {">`name`</SwmToken>.

```java
    public void setName(String name) {
        this.name = name;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="51">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="51:5:5" line-data="    public String getHomeCity() {">`getHomeCity`</SwmToken> is a getter method that returns the home city of the team. It is annotated for JSON and XML serialization, marked as required in the XML schema with the specified namespace.

```java
    public String getHomeCity() {
        return homeCity;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="55">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="55:5:5" line-data="    public void setHomeCity(String homeCity) {">`setHomeCity`</SwmToken> is a setter method that assigns the home city of the team. It takes a String parameter and sets the private field <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="55:9:9" line-data="    public void setHomeCity(String homeCity) {">`homeCity`</SwmToken>.

```java
    public void setHomeCity(String homeCity) {
        this.homeCity = homeCity;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="61">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="61:5:5" line-data="    public String getStadium() {">`getStadium`</SwmToken> is a getter method that returns the stadium name of the team. It is annotated for JSON and XML serialization but is marked as optional (not required) in the XML schema.

```java
    public String getStadium() {
        return stadium;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="65">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="65:5:5" line-data="    public void setStadium(String stadium) {">`setStadium`</SwmToken> is a setter method that sets the stadium name of the team. It accepts a String parameter and updates the private field <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="65:9:9" line-data="    public void setStadium(String stadium) {">`stadium`</SwmToken>.

```java
    public void setStadium(String stadium) {
        this.stadium = stadium;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="71">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="71:5:5" line-data="    public Integer getMatches() {">`getMatches`</SwmToken> is a getter method that returns the number of matches the team has played. It is annotated for JSON and XML serialization and is optional in the XML schema.

```java
    public Integer getMatches() {
        return matches;
    }
```

---

</SwmSnippet>

<SwmSnippet path="/rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" line="75">

---

The function <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="75:5:5" line-data="    public void setMatches(int matches) {">`setMatches`</SwmToken> is a setter method that sets the number of matches played by the team. It takes an integer parameter and assigns it to the private field <SwmToken path="rest-api-with-apikit/src/main/java/org/mule/examples/leagues/response/Team.java" pos="75:9:9" line-data="    public void setMatches(int matches) {">`matches`</SwmToken>.

```java
    public void setMatches(int matches) {
        this.matches = matches;
    }
```

---

</SwmSnippet>

# Usage

## Teams Response Wrapper

The class Team is used within the Teams class as a list to represent multiple teams in API responses. This allows the API to return a collection of teams in a structured manner.

## Team Representation in API

The Team class is used in the response package to define the structure of a team object that is serialized and sent over the API. It includes annotations for JSON and XML serialization, ensuring the team data is properly formatted for clients.

## Team Model Usage

In the model package, Team objects represent the core data structure for teams, including fields like id and name. This model is used throughout the business logic to manage team information.

## Match Composition

The Match class uses Team objects to represent the home and away teams involved in a match. This shows how Team instances are composed within other domain entities to model relationships.

## League Management

Within the League class, Team objects are stored in a HashMap keyed by their IDs, facilitating quick access and management of teams within a league. The League class also uses Team instances when generating fixtures and checking match rounds.

## Adding Teams from JSON

The League class includes a method to add teams by parsing JSON objects, creating new Team instances, and setting their properties accordingly. This demonstrates how Team objects are instantiated and populated from external data sources.

## API Layer Operations

The LeagueAPI class uses Team objects to implement API operations such as deleting a team by ID and retrieving teams filtered by city. It converts model Team instances to response Team objects to send back to clients, illustrating the transformation between internal and external representations.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTXVsZVNvZnREZW1vJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="MuleSoftDemo"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
