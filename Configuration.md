## Configuration

After NHibernateCocoon has been downloaded and installed into your project, you need to add some configuration to your web.config or app.config:

```xml
<configuration>
    <configSections>
        <section name="nhibernateCocoon"
                 type="NHibernateCocoon.ConfigSectionHandler, NHibernateCocoon" />
    </configSections>

    <nhibernateCocoon>
        <fluentMapping assembly="assembly_that_contains_your_fluent_mappings" />
        <transactionScope value="batch" />
    </nhibernateCocoon>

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

The `<nhibernateCocoon>` section contains the following elements:

* `<fluentMapping>` - This is the assembly that contains the fluent mappings of your entities.
* `<transactionScope>` - This determines how transactions are managed through NHibernate. Possible values are:
  * **batch** - Transactions are started at the beginning of the request and not committed until the end of the request. Multiple saves, updates, deletes, etc can occur during the same request and won't be committed until the request is done. Batch is the default setting.
  * **statement** - Transactions are started and committed for each save, update, delete, etc during the request. Multiple saves, updates, and deletes results in multiple transactions during the request.

NOTE: NHibernate transactions are not used when reading data; they only occur when data changes are required. In NHibernateCocoon, transactions are used in the following methods: Save(), SaveOrUpdate(), SaveAndEvict(), Evict(), Update(), Merge(), Delete().