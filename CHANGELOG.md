# Changelog

## 0.17.2

| Area | Change |
|------|--------|
| build | Upgrade sbt to 2.1.2 (bundled Scala 3.9.0 LTS) |
| build | Upgrade sbt-version-policy 3.3.0 → 3.4.0、sbt-pgp 2.3.1 → 2.4.0 |

| Dependency | From | To |
|------------|------|-----|
| logback (classic, core) | 1.6.6 | 1.6.8 |
| typesafe-config | 1.4.9 | 1.4.10 |
| Spring (beans, tx, aop) | 7.0.10 | 7.1.0 |
| Hibernate (core, jcache) | 7.4.14.Final | 7.4.17.Final |
| iText (kernel, layout, forms, sign, bouncy-castle-adapter) | 9.8.0 | 9.8.1 |
| lettuce-core | 7.7.0.RELEASE | 7.9.0.RELEASE |
| jedis | 8.0.2 | 8.1.0 |
| Netty (common, handler, transport) | 4.2.19.Final | 4.2.21.Final |
| plantuml | 1.2026.8 | 1.2026.10 |
| postgresql | 42.7.14 | 42.7.15 |
| mssql-jdbc | 13.6.0.jre11 | 13.6.3.jre11 |
| mockito-core | 5.24.0 | 5.25.0 |
| tomcat-embed-core | 11.0.27 | 11.0.29 |

`hibernate-jcache` stays aligned with `beangle-hibernate-core` at `7.4.17.Final`.
Spring 7.1.0 is a minor upgrade, verified against `cdi` and `data`.

## 0.17.0

| Area | Change |
|------|--------|
| scala | Default scalaVersion for consumer projects: 3.3.8 → 3.9.0 (LTS) |
| build | Upgrade sbt to 2.0.9 |
| build | Add `-Xcheck-macros` to scalacOptions（宏卫生检查，跨 splice 复用 Expr 等写法会直接报错） |
| build | Require JDK 25+: `scalacOptions -Xtarget:25`、`javacOptions --release 25` |

| Dependency | From | To |
|------------|------|-----|
| slf4j (api, jul-to-slf4j) | 2.0.18 | 2.0.19 |
| snakeyaml | 2.6 | 2.7 |
| protobuf-java | 4.36.0 | 4.36.2 |
| byte-buddy | 1.18.12 | 1.18.14 |
| plantuml | 1.2025.10 | 1.2026.8 |
| jgroups | 5.5.6.Final | 5.5.7.Final |
| netty (common, handler, transport) | 4.2.9.Final | 4.2.18.Final |
| h2 | 2.4.240 | 2.5.250 |
| mssql-jdbc | 13.2.1.jre11 | 13.6.0.jre11 |
| tomcat-embed-core | 11.0.25 | 11.0.26 |

## 0.16.2 (2026-08-11)

| Area | Change |
|------|--------|
| build | Upgrade sbt to 2.0.8 |

| Dependency | From | To |
|------------|------|-----|
| logback (classic, core) | 1.6.1 | 1.6.3 |
| freemarker | 2.3.34 | 2.3.35 |
| protobuf-java | 4.35.1 | 4.36.0 |
| Spring (beans, tx, aop) | 7.0.8 | 7.0.9 |
| Hibernate (core, jcache) | 7.4.5.Final | 7.4.6.Final |
| byte-buddy | 1.18.8 | 1.18.12 |
| jedis | 7.5.3 | 8.0.1 |
| lettuce-core | 7.6.0.RELEASE | 7.7.0.RELEASE |
| greenmail | 2.1.12 | 2.1.13 |
| tomcat-embed-core | 11.0.24 | 11.0.25 |
| undertow-core | 2.4.2.Final | 2.4.3.Final |
| undertow-servlet | 2.0.1.Final | 2.0.2.Final |

## 0.16.1 (2026-08-07)

| Area | Change |
|------|--------|
| build | Upgrade sbt to 2.0.5 |

| Dependency | From | To |
|------------|------|-----|
| log4j-to-slf4j | 2.26.0 | 2.26.1 |
| logback (classic, core) | 1.5.34 | 1.6.1 |
| msgpack-core | — | 0.9.12 (new) |
| Hibernate (core, jcache) | 7.4.1.Final | 7.4.5.Final |
| iText (kernel, layout, bouncy-castle) | 9.6.0 | 9.7.1 |
| pdfbox | 3.0.7 | 3.0.8 |
| jedis | 7.5.2 | 7.5.3 |
| jgroups | 5.5.5.Final | 5.5.6.Final |
| greenmail | 2.1.8 | 2.1.12 |
| aviator | 5.4.3 | 5.4.4 |
| jexl3 | 3.6.2 | 3.7.0 |
| postgresql | 42.7.11 | 42.7.13 |
| HikariCP | 7.0.2 | 7.1.0 |
| Oracle (ojdbc11, orai18n) | 23.26.2.0.0 | 23.26.3.0.0 |
| mysql-connector-j | 9.7.0 | 26.7.0 |
| tomcat-embed-core | 11.0.22 | 11.0.24 |
| undertow-core | 2.3.24.Final | 2.4.2.Final |
| undertow-servlet | 2.3.24.Final | 2.0.1.Final (`io.undertow` → `io.undertow.ee`) |

## 0.16.0 (2026-07-14)

| Area | Change |
|------|--------|
| build | Require sbt 2.0.2+; publish artifact suffix is now `_sbt2_3` |
| build | Upgrade sbt-pgp to 2.3.1, sbt-version-policy to 3.3.0 |
| build | Adapt Settings/Dependencies for sbt 2 API (License, Def.uncached, exclude dot syntax) |
| scala | Default `scalaVersion` for consumer projects: 3.3.7 → 3.3.8 |

**Downstream migration (sbt 1.x → 2.x):**

| Item | Action |
|------|--------|
| `project/build.properties` | Set `sbt.version=2.0.2` |
| `project/plugins.sbt` | Upgrade `sbt-beangle-parent` to this version |
| `build.sbt` | Remove `ThisBuild /` prefix; change `url(...)` to `uri(...)` |
| Shell syntax | Use slash syntax (`Test/compile`); quote multi-commands: `sbt "clean ; compile"` |
| Tests | Use `testFull` for full test runs (sbt 2 `test` is incremental) |
| CI | Update test report paths to `target/out/**/test-reports/*.xml` |
| JDK | Require JDK 17+ |

## 0.15.14 (2026-06-15)

| Area | Change |
|------|--------|
| build | Add `stubJavadoc` settings to ship a README placeholder `-javadoc.jar` instead of Scaladoc |

## 0.15.13 (2026-06-15)

| Dependency | From | To |
|------------|------|-----|
| slf4j (api, jul-to-slf4j) | 2.0.17 | 2.0.18 |
| log4j-to-slf4j | 2.25.3 | 2.26.0 |
| logback (classic, core) | 1.5.32 | 1.5.34 |
| typesafe-config | 1.4.6 | 1.4.9 |
| protobuf-java | 4.34.0 | 4.35.1 |
| Spring (beans, tx, aop) | 7.0.5 | 7.0.8 |
| Hibernate (core, jcache) | 7.2.6.Final | 7.4.1.Final |
| byte-buddy | 1.17.8 | 1.18.8 |
| jna | 5.18.1 | 5.19.1 |
| iText (kernel, layout, bouncy-castle) | 9.5.0 | 9.6.0 |
| libreoffice | 24.8.4 | 26.2.2 |
| ehcache | 3.11.1 | 3.12.0 |
| caffeine (core, jcache) | 3.2.3 | 3.2.4 |
| jedis | 7.3.0 | 7.5.2 |
| lettuce | 7.5.0 | 7.6.0 |
| jgroups | 5.5.3.Final | 5.5.5.Final |
| scalatest | 3.2.19 | 3.2.20 |
| mockito-core | 5.22.0 | 5.23.0 |
| postgresql | 42.7.10 | 42.7.11 |
| Oracle (ojdbc11, orai18n) | 23.26.1.0.0 | 23.26.2.0.0 |
| mysql-connector-j | 9.6.0 | 9.7.0 |
| tomcat-embed-core | 11.0.18 | 11.0.22 |
| Undertow (core, servlet) | 2.3.23.Final | 2.3.24.Final |

## Dependencies Update (2025-03-11)


| Dependency                         | From        | To          |
| ---------------------------------- | ----------- | ----------- |
| logback (classic, core)            | 1.5.29      | 1.5.32      |
| snakeyaml                          | 2.5         | 2.6         |
| typesafe-config                    | 1.4.5       | 1.4.6       |
| protobuf-java                      | 4.33.5      | 4.34.0      |
| Spring (beans, tx, aop)            | 7.0.3       | 7.0.5       |
| Hibernate (core, jcache)           | 7.2.3.Final | 7.2.6.Final |
| pdfbox                             | 3.0.6       | 3.0.7       |
| jedis                              | 7.2.1       | 7.3.0       |
| lettuce                            | 7.1.0       | 7.5.0       |
| jgroups                            | 5.5.2.Final | 5.5.3.Final |
| Netty (common, handler, transport) | 4.2.7.Final | 4.2.9.Final |
| mockito-core                       | 5.21.0      | 5.22.0      |


**Removed:** spring-context, spring-jdbc
