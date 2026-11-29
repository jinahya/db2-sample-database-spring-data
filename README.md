# db2-sample-database-spring-data

Spring Data JPA over the Jakarta Persistence mappings of
[`db2-sample-database-persistence`](https://github.com/jinahya/db2-sample-database-persistence), which maps the IBM Db2
`SAMPLE` database.

A scaffold so far: the build, on Spring Boot through
[`jakarta-persistence-applied-book-projects-data`](https://github.com/jinahya/jakarta-persistence-applied-book-projects-data), with
no entity or repository yet. As in the sibling `postgresql-demodb-spring-data`, upstream publishes mapped superclasses
and converters, not entities, so the entities are to be this project's own, extending those superclasses, with one
repository per entity.

## Building

The parent is `../pom.xml`, the `pom.xml` of `jakarta-persistence-applied-book-projects-data`. Upstream is a local
SNAPSHOT, of `jakarta-persistence-applied-book-projects`; install it first:

```shell
(cd <jakarta-persistence-applied-book-projects>/db2-sample-database-persistence && ./mvnw -DskipTests install)
../mvnw verify
```

Main sources compile at release 17, as upstream's; tests at 25. The build needs Java 25.

## License

[Apache License 2.0](LICENSE)

