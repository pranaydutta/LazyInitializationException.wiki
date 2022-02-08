Eager loading id design pattern where data initialization occur on spot,In Eager loading data loading happens at the time of parent data fetch
By Default: MantToOne,OneToOne

Lazy Loading: In Lazy Loading,Asociated data loaded when we explictly call getter method or size method
By Default: ManyToMany,OneToMany

LazyInitializationException:
Access the lazy loaded object outside of context of open session will result this exception


Solution:
1.Eagger Loading
2.JPQL left join
3. NamedEntityGraph & Entity Graph
4. Tansactional

 