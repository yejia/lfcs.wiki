
# **Life Framework applied to Computer Science**

---- How we understand CS as a whole and how we can teach such an understanding

Here we apply [Life Framework](http://www.opensourcelearning.org/theory-life-framework/) to our understanding of Computer Science. And through this, we can condense our understanding of vast number of topics in CS to just a very small core, and such a core will be central to our teaching of CS and Software Programming.


# Intro

Life Framework uses the concept of Life Center of [Christopher Alexander](http://www.patternlanguage.com/ca/ca.html), trying to interpret and understand Computer Science and Software Programming in term of a life system. For example, **what life centers there are, or how many layers, the relation btw centers, and btw layers.**

**Life Centers are about ownership and independence; about trust and carrying out responsibilities; about sensing of surrounding context,  adapting and evolving, re-arranging to meet the external environment. Life Centers are flowing, never fixated, responding to life and generating life, splitting into smaller life centers, forming various layers, evolving into a complex yet beautiful system with a high degree of life. Life Centers are often repetitive, and embedded, and they usually have some very distinct structures. Life centers work with each other to form bigger life centers. Life Centers are independent and thus discrete and parallel. We, human beings, as life centers ourselves, enjoying grasping the art of sensing life and creating life. Computer Science or Software Programming, is particularly the science studying these discrete life centers, how to model them, how they interact, and how to create them and evolve them.**

CS or Software Programming is a bridge btw human world and physical world, or a bridge between human science and physical science. There are many layers btw them. **On each layer there are abstract modeling of life centers, and parallel/concurrent activities and interaction among these centers.**

**Abstract modeling is abstracting of the space made of life centers; Parallel/concurrent is the interaction or communication among life centers, performing activities; Agile Programming is the evolution of life centers and their life cycles. The latter two have the activity of time involved.**

In this document, I intend to cover a few layers of them, and outline some principles in the process. As I make progress, more examples will be added to this document. As the document (or book?) completes, it should cover all topics of CS/Software Programming.

In this document, I am going to use CS/Software Programming interchangeably, with CS referring more to the theoretic part and Software Programming referring more to the practice part. But essentially, I regard them as the same.


# The knowledge about Life Centers for CS/Software Programming

When you perceive programming at the life center level, it is very easy to see universal things in different subjects of programming. What you learned from one subject can be easily applied to another subject. 

For a simple example, list is about a list of life centers, which can be sorted or reversed. Treating string as a list of characters, string of words can be reversed and then reverse each word.  

Numbers of life centers are usually very limited. So if you work based on life centers, you reduce a lot of unnecessary computation. And evaluated from life center concepts, you can easily see if your modeling has redundant info and thus can be further improved. 

For example, for the palindromic problem, by finding better life centers (possible positions of center of palindromic substrings), the complexity of the solution can be reduced.

Equivalence in space. Although different representations in space, but they can be equivalent. So usually various space transformation can be done to check the equivalence of space of life centers.

Talking about different forms of space, they differ in what info is stored directly, and what can be inferred. What to store can be an issue of determining what life centers to work with, probably. 

For example, in each of graph representation (adjacency list, adjacency matrix, edge list or using incidence matrix),  some types of infos can be obtained directly, while other infos need to be inferred.

Life centers are with certain types of structure. For example, "loop" or "recursion" can be seen as modeling basic structures of life centers. They are even essential structures of life centers in the nature. The "loop" models repetitive structure and the "recursion" models the embedded structure, both quite universal patterns in the nature. For example, from a tree, you can see both repetitive and embedding structures in its branches, leaves, and roots.

The storage or physical representation of infos matters in term of computation. For example, binary or decimal carries the same info, but using which representation affects computation speed. So is graphs represented in adjacency list or matrix for different cases. So picking good modeling of life centers matters a lot in term of computation efficiency.

For each physical representation of the info, humans still need to apply meaning to it. For example, with matrix representation of graph, the direction needs to be defined and applied by human. Even for adjacency list, if you don't apply meaning, it just means nothing or can mean anything. So the physical representation also carries human concepts and interpretations in it.

So the so called objective thing (physical representation) are just for the convenience of human beings, from human perspectives. It is all for computation in humans' minds, for some subjective usage, according to humans' wholly understanding of the domain. Thus comes what we call knowledge, which is subjective in this sense. So I propose the following hypothesis: Programming, at the layer touching the human world, is to model life centers in the human knowledge. At this end, you can create many virtual layers and is more a world of imagination and telling good stories. At the physical layer or the layer touching the machine, data integrity needs to be guarded, which are the actual "states" that programming code are meant to change ultimately. At this end, it is more a world of rigid physical science.

More... TODO:


# Abstraction on various layers

How can we model life centers on various layers? 

## Data Structure level

Most common data structures for programming: list(array, set, linked list, stack, queue), map(hash, associative array, hash table), graph(including trees).

However, if on the machine level, e.g. in memory, there is only two data structures: array and linked list (object referencing can be considered as linked list as well). Other data structures are built on top of these two basic data structures.

List(array, set, linked list, stack, queue), map(hash, associative array, hash table) are only interested with grouping of life centers (with or without orders). Graph (including trees) are interested in relations among life centers. Basic values of life center are value of the basic units: number, string, boolean (normally this is for logic instead of data), datetime and so on (But the most important and common are number and string).

When programming in the human world, these data structures can be quite sufficient in modeling various things, although more abstract layers can be built on top of them.

Hash vs. Bloom filter: Shifting of space/time, and also with some sacrifice of accuracy (reduced info stored).


## Relational, OO, XML or JSON Document

Relational model is mainly from storing and querying perspective, It needs to store data flatly, so it finds entities, and their relations, storing each of them in a table, and use foreign key to reference them. Nosql, however, thinks in a lot of cases some entities don't need to occupy a special table. They can just get embedded inside other entities, and nosql probably already don't need to be that flat.

Relational model, from its initial design goal, is for performance and integrity, although a lot of integrity stuff can be relaxed or done by code.

Document like xml, json or yaml, are essentially a human perspective. Thus it would be really inconvenient to use id and to reference to other documents. So mostly smaller entities just get embedded in the documents, and you can use programming logic to do a lot of integrity checking. And you can do the query on documents as well. We notice that XML has tree like structure, maybe it is because human mind is specially tuned toward tree like structure, at least it is easier to hold in memory and reason about. Later in Life Centers in Knowledge Engine section I will cover this.

Object model, needs to associate a relation with an object, since it is not from storage perspective anymore. It is from human perspective. Sometimes, you might need to put the relation in both objects (the two entities holding that relation) if there is such business logic needed. Redundant? Not really, since it is not storage/data perspective, it is from function perspective. But putting function associated with relation in both entities can be not that KISS to many people. So you can create a function (or in java a system level class with static methods that are actually just functions).

Object can have redundancy, since object is actually a virtual layer instead of the data itself. So this is probably the major cause of ORM mismatch headache. But xml, as data, cannot have redundancy (at least not as arbitrary as objects. It is much easier to abuse redundancy on a virtual layter, after all.), unless u use it to describe actions. Hibernate uses xml to map objects to relational, which is interesting.

In oo model, you need to have clear life centers. So usually you make one entity of a relation the major center, and the other affiliated. Such as in Knowledge Engine, snippet has functions to update its tags. Potentially you can also add a function to the tag to get all snippets of a tag. But more KISS way is to make that a query, e.g. to query all snippets of a tag.

So OOP was regarded like the Bible for decades in the past, which turned out to be just a hype. OO is a bit off, and doesn't actually model well. To do effective design in programming, you can just focus on centers with properties to change. e.g. data/states, how they should be changed, and parallel such change with time. The key is telling a good story. 

What OO are thinking should actually be done by agents, the actor model. For example, like in the airport, the conveyor belt just carry the items of baggage so people know to go there to find their baggage. To model it with programming, you just make an artifact like the conveyor belt and put people's baggage (in digital form of course) on it. You don't need an agent-like object to model the conveyor belt. People, however, are like agents, and can walk around and respond to things. JINI, the idea of flying objects, is actually about agent.

So xml and OO as life center models are not quite the same. XML has attributes, which function very much like tag (tag as the web2.0 tag) so u can select elements based on attributes. Also u can have an xml without schema, this is quite like [Properties patterns](http://steve-yegge.blogspot.com/2008/10/universal-design-pattern.html), where you can just have an object without having to define the class (the so called object template). Also xml don't quite have map data type (attributes cannot have complex values).

In general, using OO for modeling can be more flexible than xml. But for data itself, you can use relational or nosql(documents or key/value pairs) to model it.

So as long as the data is safe, you can model however you want. And at the layer touching the human world, it is better to model in a way that is natural for humans to comprehend. Human world is of meanings and stories. So at that layer, it is better to just tell stories. Good story-telling naturally make things KISS.

ORM: Mapper Pattern or Active Record Pattern

Case Study: JAXB

JAXB converts tag attributes into fields of the object representing that tag. But because fields are not exactly the same as attribute (you can select tags having the same attribute), it uses @XmlAttribute to mark it (frankly the purpose might just be to differ it from @XmlValue). Personally, I feel since attribute won't have complex content type, it might be better to use a map for it instead of using a field for an attribute.

More... TODO:

Case Study: Hibernate

TODO:


#### **Inheritance or not?**

Relational db tables can have inheritance, letting the child tables adding extra fields, but foreign key referencing parent's id; markup can have inheritance, to replace parts of the base markup, or to add extra. Object can have inheritance too, just don't overuse it (or avoid if u can) because inheritance brings complexity.

If data has inheritance, maybe then it is natural to use inheritance for objects?


#### **Understand the abstract modeling of various programming languages**

[Properties patterns](http://steve-yegge.blogspot.com/2008/10/universal-design-pattern.html) embodied by Lua and Javascript. Lua is also a language that uses the Properties Pattern as its central design. Its central Table structure is remarkably similar to JavaScript's built-in Object, and Lua also uses prototypes rather than classes.

Python or Java, which one is the language for the web?

Scripting languages work with hosts' objects, and needs to work with various hosts. So no wonder scripting languages get the hang of life center modeling best. Scripting languages are usually closer to the human world, e.g. with focus on interaction of various life centers.

**Object patterns:**

SOLID

GRASP


## Microservices

Microservices might be the infrastructure for the new programming paradigm, and running on top of human data (info? knowledge?). This might be particularly suited for building consciousness software, which is for domains that are consciousness heavy. For more, read on [Microservices Architecture Design for Knowledge Engine](https://github.com/yejia/lfcs/wiki/Microservices-Architecture-Design-for-Knowledge-Engine)

Microservice language like jolie makes communication protocol (http, tcp/ip...), concurrent and parallel just underlying running infrastructure ("machine"), so you just focus on building your abstraction model with microservices.


# Parallel/concurrent activities and interaction among these centers. How to model them?

The world is essentially parallel. However, in this parallel world, we need to guard the integrity of the data.


## Guarding Data: ACID and BASE

Thread safety for data structures and for frameworks


## Communication or Interactions btw Life Centers


#### Blocking/non blocking, sync/async


#### Pipelines of calling

Async, timeout, msg queue, 


#### Messaging, queue, event-driven

Make stronger and more independent centers: Non blocking and async

Message queue: within the same process, or among different processes or machines. Message itself becomes a center, together with the queue.

The whole system more available, faster response, and able to handle concurrent requests

Async, event-driven at language level and framework or server level 


## Stronger life centers: go beyond machine and respond to life

SOA

SOA, independent of processes, machines, languages. Independent of protocols: TCP/IP, HTTP, Loose coupling: message queue, or even agreed ways of database storage

Relaxing of SOAP to REST: humans are usually part of computation, and should be included instead of excluded. Things become much simpler if conventions are set up and shared understanding is achieved. For example, WSDL may not be needed. For a small company, developers know where to find services.


## Layering: 


#### Cache: Cache is a virtual layer of virtual states.

You can have as many virtual layers as you want.

You can cache a copy of the states in the virtual layer, or you can create transient states that help you compute the states that the software program used to represent the domain and are meant to be changed.

The 7 Layers of the OSI Model

OS is a virtual layer of the hardware, JVM or python interpreter is a virtual layer, consistent hashing is also like a virtual layer.  

Separating of apps and data

Distributed services

Data:

Distributed data and files


## Partitioning: splitting of life centers

Different centers

App

Data

Computation

Issue of partition:

Solutions:

Routing algorithm: hashing

Separate write and read of data

Partition of biz domains

**Coordination of life centers:** can be viewed either as a layering (managing layer) or a partitioning (manager role)


## Group behaviors of life centers: repetition and embedding are universal

**Repetition**:

Cluster: repetition of the same or repetition of different

cluster having the same life centers: load balancing algorithm; 

cluster having different life centers: routing algorithm

Cache cluster: layering+repetition

Pool, such as pool of resources, especially those consuming large resources to create and destroy. Similar to cluster, but more resource perspective, and are objects pool

Another way to save on resources is singleton.

Repetition achieve redundancy: duplicated copies (cluster, backup) (for performance, for availability and for safety)


# Criteria evaluating a life system: how life centers work together to build a system of a high degree of life

For a system, a higher degree of life usually mean that it performs faster, can respond to higher demands or more varieties of demands, which for software system translate to Performance, Availability, Scalability, and Extensibility.

## How they perform under a high volume of concurrent requests


### **Performance**: 

Criteria: concurrency, throughput (TPS, HPS, QPS)

Performance eventually falls on the physical basis of life centers: the machines

Measurement: system load, memory, cpu, i/o (disk, network) ; monitoring

If performance cannot be maintained, you then need to split life centers, so you can add more machines (thus more horsepower) into the system (layering, partitioning, then utilizing repetition). Or with more and better life centers, you can be better at coordinating activities to achieve concurrency (coroutine), or if you have more copies of data or cpu, you can do parallel write/read or computation. 

Or you can reduce the external pressure by: reducing the requests (better life centers, combine files...); reducing the distance (cache); reduce computation (cache), or reduce waiting time (faster interaction among life centers: async), reduce data in transmission (compression, reduce cookie), reduce generating and destroying of life centers (pool, jvm gc--reduce full gc), reduce layers (no data conversion)

Sometimes performance goes against scalability. So for simple system, no need to split into many layers or many life centers. Maybe one machine and a simple architecture already meet the needs and is the fastest.


##### At the browser: 

reduce http requests; use browser cache (use versioned file name to update); gzip, effective for text files; css on top of page, and js on bottom of page; reduce cookie (separate domain names for static files, only possible after partitioning of life centers)


##### At the network transportation: 

CDN (cache), reverse proxy (cache-- static and dynamic, load balancing with cluster). 


##### At the app server: 

Cache: Memcached


###### At more micro level: the program itself:

Concurrency and Parallel

Reduce generating and destroying of life centers (pool, jvm gc--reduce full gc)

Data Structure: better life centers

Async

Event driven


##### At the data layer: 

Finding data quickly: indexing (layering+sorting): B+ or LSM

Partitioning into blocks and different classes

Concurrent writing/reading

RAID VS. HDFS

Scalability
### **Availability**: 

Solution: the principle is don't bind things into one, split them, protect crucial ones, and provide alternative paths, provide fallback, monitor (heartbeat, watcher)

Redundancy (repetition in each layer and failover) and separation

Repetition: achieve redundancy, cluster and load balancing, failover, CI, layering with various life centers

Separation: disaster isolation by separation into different life centers; defense mechanism (timeout, fallback, threshold); separate different business into different 


##### For app layer:

States in the app layer: session

Session management: sync sessions to all machines (not good for a big system); sticky session; store session in cookie; specialized sesion servers, split of app servers into stateless app server and session servers (using distributed cache or database--like django, or write custom session management platform for things like SSO)


##### For service layer: 

Might separate into layers of different priority, high priority have better hardware, better devops response. Also separate them to prevent disaster spreading to the whole system.

Interaction among life centers: **timeout**. For app layer, normally web servers have timeout and **failover** mechanism. (or normally use heartbeat)

**Async**

Fallback: reject or close

Idempotence


##### For data layer:

Duplicated copies: for example, make copies when writing. Examples: HDFS, or database.

Cold or Hot (async, sync)

Failover


##### CAP: for data

Data consistency: strong consistency, user consistency, eventual consistency


##### Monitoring:

Log

Alert

**Performance and availability are actually the same thing. Not available is just the worst of performance. Scalability and extensibility, however, are two aspects of how the system can respond to changes: either change in external pressure or more varied needs, or we can say more users in term of volume or diversity. So scalability and extensibility, are what we humans usually identify as life. So below we examine how the degree of life of a system can be improved.**

### **Scalability**: the ability to throw more horsepower into it

Solutions:

Split into many layering and life centers: app/service, cache, database

Then all about how to add repetition at each layer. The key is whether there is data/states involved. 

App layer:

Repetition of the same life centers: cluster. And thus load balancer: detecting the joining or leaving of servers in the cluster.Can be achieved at different locations at the pipeline or different layers of the networking model (DNS, http, ip, data link--LVS)

Routing algorithm is actually load balancing algorithm, mostly based on load of each life center: RR, WRR, random, least connection, source hashing

Cache layer:

Repetition of different life centers

Routing algorithm: remainder, consistent hashing, consistent hashing with virtual nodes

Database layer:

Relational: 

Duplicated copies, split read and write, 

Split business (horizontal partition)

Vertical partition

Different from cache layer, for data layer, the biggest problem comes from the fact that you need the whole db for query, and often that can even involve table join. One solution is to separate out the query part, such as to elasticsearch, the db becomes just the storage place to retrieve the actual data. 

ACID issues:...

Nosql: sacrifice on sql and ACID


### Extensibility: evolution of adaptivity of life centers

Solutions:

Split into many layering and life centers

Integration or communication: distributed msg queue (msg queue becomes a strong life center), essentially an event driven architecture. 

Msg queue server: no state, can be repetition with the same life centers. 

Loose coupling: strong and independent life centers

The "right" life centers

SOA

Extensible data

ColumnFamily


## Safety

Attacks: fake identity; injection (sql, os)

**Trust**: clients normally cannot be trusted, while servers can be trusted

Cooperation of some clients, such as the browser(headers like referrer, cross-origin*)

If identity can be trusted, if communication channel can be trusted, if user input content can be trusted, how your content is exposed

**Identity**: 

How to check identity: I have your info stored (username/password, public key); verified by trusted parties (certificate for  either server or client, normally for server), or just ask if you trust the other (like trust the server and store know_hosts)

To speed things up, issue a **token** after authentication, valid for a short period of time.

Identity of form: token (as in against csrf)

Technique used: **encryption**

Asymmetric: secure the **identity** (the person having the private key: send to him using his public key, verify it is from him using his public key). Usually for passing the symmetric key or passing master secret for generating the symmetric key. 

Symmetric encryption (via symmetric key): to pass the content, secure the **communication channel**

SSL

SSH

**User content**: check input, cleanup, change filename (no long name), store separately 

Safety measure built inside web frameworks:

Length limit on input fields, like in ORM's fields, TODO:

**Distributed transaction: Consensus building**

Paxos, two-phases, three-phases, Byzantine fault tolerance, WAL

Concurrency model: 

How many number of threads to start: proportional to number of cpu cores, and i/o wait time. 

This is just like how humans handling concurrency. 

Guarding the data from concurrent modification:

No states

Create states within each thread

Lock and various lightweight locks

**Rich vs Anemic Domain Model：**


# Case Analysis


### Memcached:

Slab_class, slab, chunk. Different life centers for data of different sizes. Repetition of life centers (slabs and chunks)


### HDFS:

In blocks. When writing, write to two other machines as well, achieve duplicated copies. 

When reading, concurrent read of many blocks of a file, using MapReduce. 

NameNode and DataNode

NameNode has just one instance, is like a virtual layer on top of DataNode, managing DataNodes, using load balancing to assign a datanode for the client to write


### HBase

on top of HDFS

HRegionServer, HRegion, HFile. 

HMaster as a coordination/management layer: has info of HRegion (key ranges, on HRegionServer). Availability of HMaster: duplicated copies, managed by zookeeper, consensus to select a master. 


### HBase vs Cassandra


### Java Memory Model:


# Agile Programming and Lean Practice, the evolution of life centers


#### **Rapid Prototyping**


#### **Refactoring**


#### **Telling good stories**


#### **The process of creating life**

Versioning

Branching

CI

A/B 

Identify life. Iterative process to bring about life.


# Life Centers in Knowledge Engine

Knowledge Engine is essentially software about consciousness. It is a digitization of human consciousness. With the right digitization of human consciousness, we shall see revolutionary change not only in learning, teaching and knowledge management, but also in anything that is heavily involved with human consciousness, such as project management, time management, CRM, and so on.

So for consciousness software, we might need an abstraction layer that is higher than the basic data structure, or even higher than the models of OO, relational or nosql. Short snippets instead are used to be the basic units our software is built upon. Tags with namespace can be used to program logics including various ways of rendering.

A graph displayed like a tree by allowing storing a copy of a node in multiple places, which might be how consciousness works. The node is referenced but mind displays and accesses it like a tree.

Human mind might be specially tuned toward tree like structure, at least it is easier to hold in memory and reason about.

Microservices is intended to be the programming paradigm that we use to program with services of snippets, tags, and so on.

For more details, please read [Microservices Architecture Design for Knowledge Engine](https://github.com/yejia/lfcs/wiki/Microservices-Architecture-Design-for-Knowledge-Engine)


# Reading List

Nature of Order: http://www.natureoforder.com/

Prototype-based programming: [https://en.wikipedia.org/wiki/Prototype-based_programming](https://en.wikipedia.org/wiki/Prototype-based_programming)

The Art of Computer Programming: [https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming](https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming)

Gödel, Escher, Bach: An Eternal Golden Braid: [https://www.amazon.com/G%C3%B6del-Escher-Bach-Eternal-Golden/dp/0465026567](https://www.amazon.com/G%C3%B6del-Escher-Bach-Eternal-Golden/dp/0465026567)

Wolfram Language: [https://en.wikipedia.org/wiki/Wolfram_Language](https://en.wikipedia.org/wiki/Wolfram_Language)

A New Kind of Science: [http://www.wolframscience.com/nks/](http://www.wolframscience.com/nks/)

Agent-oriented programming: [https://en.wikipedia.org/wiki/Agent-oriented_programming](https://en.wikipedia.org/wiki/Agent-oriented_programming)

大型网络技术架构: [https://book.douban.com/subject/25723064/](https://book.douban.com/subject/25723064/)