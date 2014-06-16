## Download the NuGet Package

NHibernateCocoon is [available via the NuGet repository](https://www.nuget.org/packages/NHibernateCocoon) and is the preferred method of adding it to your projects. You can do this a couple different ways:

* **Add Reference** - In your Visual Studio project, right-click on References and select Manage NuGet Packages. Search online for `NHibernateCocoon`, then click the Install button.

* **Package Manager Console** - In Visual Studio, go to Tools > NuGet Package Manager > Package Manager Console. At the PM> prompt, type `Install-Package NHibernateCocoon`.

Installing NHibernateCocoon from NuGet ensures the following dependencies are also retrieved/installed:

* NHibernate
* FluentNHibernate
* Iesi.Collections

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
        <transactionScope value="request" />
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
  * **request** - Transactions are started at the beginning of the request and not committed until the end of the request. Multiple saves, updates, deletes, etc can occur during the same request and won't be committed until the request is done. This is the default setting.
  * **method** - Transactions are started and committed for each save, update, delete, etc during the request. Multiple saves, updates, and deletes results in multiple transactions during the request.

NOTE: NHibernate transactions are not used when reading data; they only occur when data changes are required. In NHibernateCocoon, transactions are used in the following methods: Save(), SaveOrUpdate(), SaveAndEvict(), Evict(), Update(), Merge(), Delete().