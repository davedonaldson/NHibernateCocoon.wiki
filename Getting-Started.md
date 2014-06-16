## Download the NuGet Package

NHibernateCocoon is [available via the NuGet repository](https://www.nuget.org/packages/NHibernateCocoon) and is the preferred method of adding it to your projects. You can do this a couple different ways:

* **Add Reference** - In your Visual Studio project, right-click on References and select Manage NuGet Packages. Search online for NHibernateCocoon, then click the Install button.

* **Package Manager Console** - In Visual Studio, go to Tools > NuGet Package Manager > Package Manager Console. At the PM> prompt, type `Install-Package NHibernateCocoon`.

Installing NHibernateCocoon from NuGet ensures the following dependencies are also retrieved/installed:

* NHibernate
* FluentNHibernate
* Iesi.Collections

## Configuration

After NHibernateCocoon has been downloaded and installed into your project, you need to add some configuration to your web.config or app.config:

`<configuration>
    <configSections>
        <section name="nhibernateCocoon" type="NHibernateCocoon.ConfigSectionHandler, NHibernateCocoon" />
    </configSections>

    <nhibernateCocoon>
        <fluentMapping assembly="assembly_that_contains_your_entities_and_maps" />
        <transactionScope value="batch" />
    </nhibernateCocoon>

    <system.web>
        <httpModules>
            <add name="NHibernateSessionModule" type="NHibernateCocoon.NHibernateSessionModule, NHibernateCocoon" />
        </httpModules>
    </system.web>

    <system.webServer>
        <validation validateIntegratedModeConfiguration="false" />
        <modules>
           <add name="NHibernateSessionModule" type="NHibernateCocoon.NHibernateSessionModule, NHibernateCocoon" />
        </modules>
    </system.webServer>
</configuration>`