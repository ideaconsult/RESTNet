REST application classes

originally a fork from [AMBIT REST](https://ambit.svn.sourceforge.net/svnroot/ambit/trunk/ambit2-all/ambit2-rest) classes.
More information on AMBIT at http://ambit.sourceforge.net .


JAR and WAR artifacts are available via [Maven repository](https://nexus.ideaconsult.net/#nexus-search;quick~restnet)


Test database (as per aalocal-test Maven profile) 

     CREATE DATABASE `aalocal_test` /*!40100 DEFAULT CHARACTER SET utf8 */;
     GRANT ALL ON `aalocal_test`.* TO 'guest'@'localhost';
     GRANT UPDATE,DROP,CREATE,SELECT,INSERT,EXECUTE, DELETE, CREATE ROUTINE, ALTER ROUTINE on `aalocal_test`.* TO 'guest'@'localhost';

## CI and snapshots

Pushes and pull requests to the branches below run Maven verification
without Nexus credentials.
After an upstream snapshot changes, use
**Actions → Maven CI → Run workflow** on the desired branch
to rebuild against Nexus. Leave **Publish snapshots** unchecked for verification.

The `master` branch builds `1.1.5-SNAPSHOT`. The `modbcum_update` branch builds
`1.2.0-SNAPSHOT`.

Use JDK 8. CI compiles tests and packages test JARs without executing the tests.

```sh
mvn -U clean verify -DskipTests=true
```

### Publishing

An administrator must first restrict the `nexus-snapshots` environment to the
branches above and set its `NEXUS_USERNAME` and `NEXUS_PASSWORD` secrets for
snapshot uploads only. The repository variable `NEXUS_PUBLISH` controls publication.

- Unset or `disabled` permits verification only.
- `manual` enables publication through **Run workflow** with **Publish snapshots** checked.
- `automatic` also publishes successful pushes to both branches.

Publication rebuilds the verified commit on a fresh runner and skips test execution
while retaining test JARs. It rejects superseded revisions. Maven uploads can fail
partway through, so inspect Nexus before retrying. Keep only one CI publisher
active for each snapshot version.
