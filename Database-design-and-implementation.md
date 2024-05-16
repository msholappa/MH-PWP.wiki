# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

Table Event

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer|Unique database id|Internal database ID for the Event row|Primary key, Unique|-| 
|name|string|Any printable string|Event's unique name in the system|Unique|-| 
|games|object list|Objects of class Game|All Game objects in the event|-|Relationship to event games|
|members|object list|Objects of class Member|All Member objects in the event|-|Relationship to event members| 

Table Member

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer|Unique database id|Internal database ID for the Member row|Primary key, Unique|-| 
|nickname|string|Any printable string|Member's unique name in the event|Unique|-|
|event_id|integer|Database ID of the game's event|Foreign key to Event database row|Foreign key|Event row|
|bets|object list|Objects of class Bet|All Bet objects of the member|-|Relationship to member bets|
|event|object|Object of class Event|Event that member belongs to|-|Relationship to member event| 

Table Game

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer|Unique database id|Internal database ID for the Game row|Primary key, Unique|-| 
|event_id|integer|Database ID of the game's event|Foreign key to Event database row|Foreign key|Event row|
|game_nbr|string|May be number or other text|Game's unique number in the event|Unique|-|
|home_team|string|Any printable string|Game's home team's name|-|-|
|guest_team|string|Any printable string|Game's guest team's name|-|-|
|home_goals|integer|Zero or positive number|Game's home team's goals|-|-|
|guest_goals|integer|Zero or positive number|Game's guest team's goals|-|-|
|event|object|Object of class Event|Event that member belongs to|-|Relationship to member event| 
|bets|object list|Objects of class Bet|All Bet objects of the game|-|Relationship to game bets|

Table Bet

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer|Unique database id|Internal database ID for the bet row|Primary key, Unique|-| 
|game_id|integer|Database ID of the bet's game|Foreign key to Game database row|Foreign key|Game row|
|member_id|integer|Database ID of the bet's member|Foreign key to Member database row|Foreign key|Member row|
|home_goals|integer|Zero or positive number|Member bet's home team's goals|-|-|
|guest_goals|integer|Zero or positive number|Member bet's guest team's goals|-|-|
|member|object|Object of class Member|Member that bet belongs to|-|Relationship to bet's member| 
|game|object list|Object of class Game|Bet object's game|-|Relationship to bet game|

Table ApiKey

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|key|integer|Unique database id|Internal database ID for the ApiKey row|Primary key, Unique|-| 
|event_id|integer|Database ID of the ApiKey's event|Foreign key to Event database row|Foreign key|Event row|
|admin|boolean|True or False|1 = admin-only-key, 0 =  normal key|-|-|
|event|object|Object of class Event|ApyKey object's Event|-|Relationship to Event|

![Database Schema](https://github.com/msholappa/MH-PWP/blob/main/sportbet-app/sportbet/doc/database-schema.png)

ONLY FOR ILLUSTRATION PURPOSES: pyreverse-generated (faulty) class diagram from database definition models.py
![pyreverse generated (faulty) class diagram from models.py](https://github.com/msholappa/MH-PWP/blob/main/sportbet-app/sportbet/doc/models.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design|Mikko Holappa|2h| 
|Dataabse implemenation|Mikko Holappa|10h| 