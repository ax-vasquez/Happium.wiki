There are 6 requirements in order for Happium to work:
1. Java 8 (`JAVA_HOME` must be set to the JDK directory location - e.g. `..\jdk1.8.xxxxxx`)
     - Additionally, you must add the `bin` directory of the JDK to your system PATH variable - e.g. `..\jdk1.8.xxxxxx\bin`
2. Android SDK (`ANDROID_HOME` must be set to Android SDK location - e.g. `..\Android\SDK`)
3. Android Debug Bridge (`adb`)
4. PostgreSQL installed (any recent versions should be fine - the `hibernate` ORM is used to interact with the database, so PostgreSQL is entirely optional)
     - The only real requirement is that you have implemented and fully-configured some sort of local database storage (*it must be [supported by Hibernate](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#database-dialect)*)
     - Configure database connection settings in `dataSource()` bean in `DatabaseConfiguration.java`
5. Node.js must be installed (for `npm`)
6. Appium must also be installed (via `npm install -g appium`)
