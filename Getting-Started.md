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

## Source Control and Build

The source code for NHibernateCocoon is managed using GitHub, which uses git for source control. To get the source code, you have a couple options:

* Forking - If you'd like to modify NHibernateCocoon and contribute your changes back into it, then the best option is to fork the repository and issue a pull request.

Our source-control is Git using Github, and you have two options available. If you plan on modifying Fluent NHibernate and contributing back to us, then you're best forking our repository and sending us a pull request. You can find out more about that on the github guides site: forking and pull requests. The other option is a direct clone of our repository, but that will leave you in an awkward state if you ever do plan to contribute (but it's fine if you don't).

Our repository is located at: http://github.com/jagregory/fluent-nhibernate

Again, we recommend forking our repository; if you don't want to do that, you can do a direct clone:

git clone git://github.com/jagregory/fluent-nhibernate.git

Once you've got a copy on your local machine, there are two ways you can do a build.

If you have Ruby installed: The first time you build, you should run InstallGems.bat from the Fluent NHibernate root directory; this makes sure your machine has all the gems required to build successfully. Once that's completed, and for all subsequent builds, you need to run Build.bat; this batch file runs our Rake script which builds the standard NHibernate 2.0 version and outputs it in the build directory. For more options for building, see the details of our rake script.
Without Ruby: Open up the src\FluentNHibernate.sln solution in Visual Studio and do a build, you can optionally run the tests too.
Now that you've got Fluent NHibernate built, you just need to reference the FluentNHibernate.dll assembly in your project.