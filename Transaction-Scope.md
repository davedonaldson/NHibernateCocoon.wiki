NHibernateCocoon manages the NHibernate transactions for you, but you have to tell it what kind of transaction scope you want to use. You have two options: Request and Method.

## Request Transaction Scope

By default, and if not otherwise specified, NHibernateCocoon will use request transaction scope, which means that NHibernate transactions are started at the beginning of the request and not committed until the end of the request. Multiple inserts, updates, deletes, etc can occur during the same request and won't be committed until the request is done.

You can configure NHibernateCocoon to use request transaction scope by setting the value of the `<transactionScope>` node in the `<nhibernateCocoon>` config section to "request":

```xml
<nhibernateCocoon>
    <transactionScope value="request" />
</nhibernateCocoon>
```

## Method Transaction Scope

Using method transaction scope means that NHibernateCocoon will start and commit NHibernate transactions for each insert, update, delete, etc during the request. Multiple inserts, updates, and deletes results in multiple transactions during the request. This approach gives you more fine-grained control over when data changes are made in your database.

You can configure NHibernateCocoon to use method transaction scope by setting the value of the `<transactionScope>` node in the `<nhibernateCocoon>` config section to "method":

```xml
<nhibernateCocoon>
    <transactionScope value="method" />
</nhibernateCocoon>
```
