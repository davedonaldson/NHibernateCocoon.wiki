By default, NHibernate employs a stateful session during a request. This is what allows NHibernate to provide features such as lazy loading, 2nd-level caching, automatic dirty checking, and interceptors. However, in certain cases, you might not need any of those things, in which case you could use a stateless NHibernate session instead.

## Stateful Sessions

As mentioned above, stateful sessions are what allow NHibernate to provide many of its key features, which is what most people will want and need. NHibernateCocoon supports stateful NHibernate sessions through an HTTP module named `NHibernateSesionModule`.

To configure NHibernateCocoon to use stateful NHibernate sessions you need to add the `NHibernateSessionModule` to the `<httpModules>` and `<modules>` config sections:

```xml
<configuration>
    <system.web>
        <httpModules>
            <add name="NHibernateSessionModule"
                 type="NHibernateCocoon.NHibernateSessionModule, NHibernateCocoon" />
        </httpModules>
    </system.web>

    <system.webServer>
        <modules>
           <add name="NHibernateSessionModule"
                type="NHibernateCocoon.NHibernateSessionModule, NHibernateCocoon" />
        </modules>
    </system.webServer>
</configuration>
```

## Stateless Sessions

Stateless NHibernate sessions can be a good thing as they offer some minor advantages:

* A simplified API for performing inserts, updates, and deletes
* Does not require that entities are known by the session beforehand
* Can provide some performance benefits

However, using stateless NHibernate sessions comes at a cost:

* No lazy loading
* No 1st or 2nd-level cache
* No automatic dirty checking
* No cascading operations
* No interceptors or events

If you're looking to use NHibernate simply as a way to avoid writing all the tedious raw ADO.NET code, it's possible stateless sessions might be a fit for you. NHibernateCocoon supports stateless NHibernate sessions through an HTTP module named `NHibernateStatelessSesionModule`.

To configure NHibernateCocoon to use stateless NHibernate sessions you need to add the `NHibernateStatelesSessionModule` to the `<httpModules>` and `<modules>` config sections:

```xml
<configuration>
    <system.web>
        <httpModules>
            <add name="NHibernateStatelesSessionModule"
                 type="NHibernateCocoon.NHibernateStatelesSessionModule, NHibernateCocoon" />
        </httpModules>
    </system.web>

    <system.webServer>
        <modules>
           <add name="NHibernateStatelesSessionModule"
                type="NHibernateCocoon.NHibernateStatelesSessionModule, NHibernateCocoon" />
        </modules>
    </system.webServer>
</configuration>
```