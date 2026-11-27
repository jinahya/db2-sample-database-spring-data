# db2-sample-database-spring-data

Spring Data JPA over the Jakarta Persistence mappings of
[`db2-sample-database-persistence`](https://github.com/jinahya/db2-sample-database-persistence), which maps the IBM Db2
`SAMPLE` database.

A scaffold so far: the build, on Spring Boot through
[`jakarta-persistence-applied-data-parent`](https://github.com/jinahya/jakarta-persistence-applied-data-parent), with
no entity or repository yet. As in the sibling `postgresql-demodb-spring-data`, upstream publishes mapped superclasses
and converters, not entities, so the entities are to be this project's own, extending those superclasses, with one
repository per entity.

## Building

Upstream and the parent are local SNAPSHOTs; install them first:

```shell
(cd ../../jakarta-persistence-applied-data-parent && ./mvnw install)
(cd ../../db2-sample-database-persistence && ./mvnw -DskipTests install)
../../jakarta-persistence-applied-data-parent/mvnw verify
```

Main sources compile at release 17, as upstream's; tests at 25. The build needs Java 25.

## License

[Apache License 2.0](LICENSE)

