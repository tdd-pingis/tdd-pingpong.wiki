Profiles allow different Spring application configurations to be loaded, for example to provide different environments for testing, development and production.

### Annotating and running

Beans can be annotated with `@Profile` so that they are wired when the app is run with the corresponding profile. The default profile is `dev`, meaning that unless otherwise specified, unannotated beans or beans annotated with `@Profile("dev")` are wired. The profile may be set in the properties file with `spring.profiles.active=some_profile` or manually when running the app with `gradle` or `java` with `-Dspring.profiles.active=some_profile`. Note that when running the app with `java -jar`, the `-D` flag needs to come before the `-jar` flag. For more information, please see http://www.baeldung.com/spring-profiles.

### Setting profile specific properties

Profile specific properties may be put in `applications-profile.yml` files. Profile specific properties override the properties set in `application.yml`. For more information, please see https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html