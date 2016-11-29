## Introduction
Provided by ORM Framworks. Improves performance by minimizing database access.

## Hibernate provides two types of caching

* Primary level caching 
   - Present By default
   - In same session, if you are trying to access same entity of database. Primary Cache will make sure that your request is satisfied without reaching database. It returns the same reference.
   - Across sessions, this caching is not available. multiple DB access will be incurred in this case. 

* Secondary level caching
  - Not present by default
  - Caching is available across different sessions.
  - Trying to access objects of same ids across different sessions, Secondry level cache makes sure that database is not accessed because of this.

EhCache is one Secondary Cache that goes well with Hibernate. This is provided by company like Terracotta. It can be used for Standalone mode as well as Cluster Mode.

## How secondary level Cache works
* Whenever hibernate is trying to load/get an entity, the first place it checks for this is first level cache.
* If the cached copy is not present in first level cache, the entity is lookedup in secondary level cache.
* If entity is not available in secondary level cache as well, then database query is executed. 
* The entity is then loaded into primary cache & secondary cache & finally entity is returned to application.
* Secondary level cache validate itself for modified entities. 
* If some user/process makes changes to database directly, there is no way secondary database can come to know about it until "timetoLiveSeconds" duration is expired. 
* In case of changes to database directly, you need to invalidate the cache.   



 