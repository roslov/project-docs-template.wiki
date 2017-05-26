# Code Review #

**TBC**

## Goal ##

The goal is to improve code quality, product stability and maintainability.

If no special software is used in our case, we can make code review via Bitbucket pull requests. It allows to comments source code and accept / deny pull requests.

## Accuracy and Stability Check ##

* Are tests included?
* Are major test cases covered?
* Are all requirements from the ticket description and design review covered in the code?
* Unit test should not depend on data or external service output that’s not self-generated.
* Have all tests passed successfully?
* If program A depends on program B’s output format, make sure program B has an automated test to cover the specific format as test case.
* If a new method or class is written to replace the old one, make sure the old one is marked as deprecated or removed from the code to avoid confusion to others.
* Avoid multi-purpose methods and refactor when you find them. 
* Avoid re-inventing the wheel for commonly used functionalities.
* Anything new that’s created should have its corresponding delete methods and make sure the delete method will be called at the right place.
* If database scheme should be changed, make sure that up and down migrations are added.
* All database tables and their fields should be commented (via migrations).

## Performance Check ##

* Query performance check:
    * Is the select query using the right index?
    * Can query return in reasonable response time? (must be less than server timeout)
    * Will slow queries be killed when exceeding timeout? (need to kill the actual query on db server) 
    * Bulk insert statements are faster if they are done in one big insert query.
* Table performance check:
    * Does this table have proper index?
    * If it’s a temporary view table, is there corresponding mechanism to clean it up periodically?
    * If it’s a large table and requires reading performance, is it partitioned properly?
* Bulk performance check:
    * Some caching apps allow bulk set/get that enhances performance where applicable. 
    * If the code needs to make many connections to other servers to execute actions one by one then bulk actions should be applied to enhance performance when necessary.
* When spotting a new connection to DB or other services being made in the code, make sure it does not affect performance. 
* If there’s a performance requirement, then make sure all necessary metrics (timing, counter, increment rate etc.) are reported to a monitoring tool.

## Maintainability Check ##

* Magic number or strings should be defined in config or as a constant. In some rare cases, when none of the previous can be applied, then at least write a comment to explain the magic value.
* Avoid repeating functionality, always check if existing code base already does the same thing especially for commonly used functions.
* Avoid functions that are too long. If existing function is already too long, make effort to refactor instead of adding to it.
* Is [SOLID principles ↑](http://code.tutsplus.com/series/the-solid-principles--cms-634) followed?
* Is [code style](PHP-Code-Style) followed?
    * Function name, variable name, and error or log messages should be meaningful in English language.
    * Follow naming convention for variables and function names when editing existing code.
    * If the existing convention is incorrect, then make effort to correct all instances or create a ticket to make the correction afterwards.
    * Newly added methods should be placed in meaningful class or file.
    * Newly added classes should be placed in meaningful path.
* README.md file needs to be up to date with build/compile/run/test instruction changes.
* Comments should explain the code and not translate the code.
* [HTTP status code convention ↑](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html): should use the right code for the corresponding message.

## Ops Friendly Check ##

* Always define environment variables outside of the program, no mysterious default values in the code. 
* All system level issues that ops can fix without touching programming logic should be logged as error. All programming level error should be logged as warning and monitored separately.
* All projects that are ready for deployment should have corresponding “Service Page” in wiki so that ops knows how to run and monitor the application.
* Default values for configurable variables:
    * Values that should not have defaults: hostnames, email addresses, IP addresses, etc. Identifying information is usually unsuitable for a default value — starting an application pointing at the wrong external resource is worse than having it  not start at all.
        * Port numbers are a special case — they should have default values. Port numbers are usually specified as part of external standards — for example, nobody will be surprised that your HTTP service listens on port 80.
    * Values that should have defaults: timeouts, backoff / retry parameters, counting parameters, port numbers. In general, if there is a range of acceptable values and the configuration may be subject to tuning you should include a conservative default value. It is better for an application to start but run less efficiently than to not run at all.