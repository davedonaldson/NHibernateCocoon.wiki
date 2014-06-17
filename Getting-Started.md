## Download and Install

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

* `<fluentMapping>` - This is the assembly that contains the fluent mappings of your entities. NHibernateCocoon only works with fluent mappings; legacy .hbm mapping files are not supported.
* `<transactionScope>` - This determines how transactions are managed through NHibernate. Possible values are:
  * **request** - Transactions are started at the beginning of the request and not committed until the end of the request. Multiple saves, updates, deletes, etc can occur during the same request and won't be committed until the request is done. This is the default setting.
  * **method** - Transactions are started and committed for each save, update, delete, etc during the request. Multiple saves, updates, and deletes results in multiple transactions during the request.

_NOTE: NHibernate transactions are not used when reading data; they only occur when data changes are required. In NHibernateCocoon, transactions are used in the following methods: Save(), SaveOrUpdate(), SaveAndEvict(), Evict(), Update(), Merge(), Delete()._

**IMPORTANT:** NHibernateCocoon expects NHibernate to be configured in your web.config or app.config. NHibernateCocoon will then read the NHibernate config section and pass it along to FluentNHibernate to use when building the session factory.

## Source Control and Build

The source code for NHibernateCocoon is managed using GitHub, which uses git for source control. To get the source code, you have a couple options:

* Fork - If you'd like to modify NHibernateCocoon and contribute your changes back into it, then the best option is to [fork the repository](https://help.github.com/articles/fork-a-repo) and [issue a pull request](https://help.github.com/articles/using-pull-requests).

* Clone - You can always pull down a direct clone of the repository, but doing so will leave you in an awkward state if you ever do plan to contribute back to the main project.

The recommended approach is to fork the repository, located at [https://github.com/davedonaldson/NHibernateCocoon](https://github.com/davedonaldson/NHibernateCocoon). However, if you don't want to do that, you can direct clone the repository using one of the following git commands:

```
git clone https://github.com/davedonaldson/NHibernateCocoon.git
git clone git@github.com:davedonaldson/NHibernateCocoon.git
```

Once you've got a copy of the repository on your local machine, the only way to build the project is using Visual Studio 2013. The solution file is located at src\NHibernateCocoon.sln.

## Running the Tests

The NHibernateCocoon source code includes a test project (NHibernateCocoon.Tests) you can use to see how NHibernateCocoon works against an actual database. The NHibernate.Tests project uses a self-contained [SQLite database](https://www.nuget.org/packages/System.Data.SQLite/), so you can run the tests immediately without having to setup a larger RDBMS database.

The test SQLite database is named Chinook.sqlite; named as such because it uses the [Chinook sample database](https://www.nuget.org/packages/ChinookDatabase.Sqlite/) for digital media data (artists, albums, tracks, etc).

The test fixture in NHibernate.Tests makes a copy of the Chinook.sqlite database prior to running the tests and then deletes the working database copy after the tests are completed. This ensures the tests always have the exact same state before every run, allowing you to modify test data as needed while providing the same starting point and expected results every time.

To view/manage data in the Chinook.sqlite database (or any SQLite database), we suggest either of the following free tools:

* [SQLiteStudio](http://sqlitestudio.pl/)
* [SQLite Database Browser](http://sqlitebrowser.org/)
