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


## Secondary Level Cache Configuration
* To make an Entity class eligible for caching, annotate with
  `@Cache(usage=CacheConcurrencyStrategy.READ_ONLY, region="student")`
    - Enable read-only cache (this is cache strategy). 
    - The name of cache region is "student" 

* Changes in hibernate.cfg. Enabling EhCache. Providing configuration for EhCache in file ehcahe.xml

   `<property name="hibernate.cache.region.factory_class">org.hibernate.cache.ehcache.EhCacheRegionFactory</property>`
   `<property name="hibernate.cache.use_second_level_cache">true</property>`
   `<property name="hibernate.cache.use_query_cache">true</property>`
   `<property name="net.sf.ehcache.configurationResourceName">ehcache.xml</property>`

* Configuration in ehcache.xml
   - disk of storing cache
   - Heap Memory allowed to store cache, algorithm etc configurations
    
`<?xml version="1.0" encoding="UTF-8"?>`
`<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
	`xsi:noNamespaceSchemaLocation="ehcache.xsd" updateCheck="true"`
	`monitoring="autodetect" dynamicConfig="true">`

	`<diskStore path="java.io.tmpdir/ehcache" />`

	`<defaultCache maxEntriesLocalHeap="10000" eternal="false"`
		`timeToIdleSeconds="120" timeToLiveSeconds="120" diskSpoolBufferSizeMB="30"`
		`maxEntriesLocalDisk="10000000" diskExpiryThreadIntervalSeconds="120"`
		`memoryStoreEvictionPolicy="LRU" statistics="true">`
		`<persistence strategy="localTempSwap" />`
	`</defaultCache>`

	`<cache name="student" maxEntriesLocalHeap="10000" eternal="false"`
		`timeToIdleSeconds="5" timeToLiveSeconds="10">`
		`<persistence strategy="localTempSwap" />`
	`</cache>`

	`<cache name="org.hibernate.cache.internal.StandardQueryCache"`
		`maxEntriesLocalHeap="5" eternal="false" timeToLiveSeconds="120">`
		`<persistence strategy="localTempSwap" />`
	`</cache>`

	`<cache name="org.hibernate.cache.spi.UpdateTimestampsCache"`
		`maxEntriesLocalHeap="5000" eternal="true">`
		`<persistence strategy="localTempSwap" />`
	`</cache>`
`</ehcache>`

* POM dependencies, to be used  
 <dependency>
       <groupId>org.hibernate</groupId>
       <artifactId>hibernate-core</artifactId>
       <version>4.3.5.Final</version>
     </dependency>
     
     <dependency>
       <groupId>mysql</groupId>
       <artifactId>mysql-connector-java</artifactId>
       <version>5.0.5</version>
     </dependency>
     <!-- https://mvnrepository.com/artifact/org.hibernate/hibernate-ehcache -->
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-ehcache</artifactId>
    <version>4.3.5.Final</version>
</dependency>
<!-- https://mvnrepository.com/artifact/net.sf.ehcache/ehcache-core -->
<dependency>
    <groupId>net.sf.ehcache</groupId>
    <artifactId>ehcache-core</artifactId>
    <version>2.6.9</version>
</dependency>   
    
 