NHibernateCocoon comes with two HTTP modules, both of which are responsible for managing NHibernate sessions and transactions. However, please note that only one of the HTTP modules may be used at a time.

## NHibernateSessionModule

The NHibernateSessionModule is an HTTP module that opens and closes a stateful NHibernate session during the request lifecycle. If `<nhibernateCocoon>` is configured with its `<transactionScope>` set to "request", then a transaction will start when the session is opened and will commit when the session closes.

## NHibernateStatelessSessionModule

The NHibernateStatelessSessionModule is an HTTP module that opens and closes a stateless NHibernate session during the request lifecycle. If `<nhibernateCocoon>` is configured with its `<transactionScope>` set to "request", then a transaction will start when the session is opened and will commit when the session closes.

## More Info

For more information about how to configure NHibernateCocoon, see the Configuration section of [Getting Started](https://github.com/davedonaldson/NHibernateCocoon/wiki/Getting-Started).

For more information regarding stateful and stateless NHibernate sessions and how to configure them, see [Session Management](https://github.com/davedonaldson/NHibernateCocoon/wiki/Session-Management).