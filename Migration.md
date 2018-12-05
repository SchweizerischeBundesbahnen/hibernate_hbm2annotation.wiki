# Migration

## Before you begin
While it's generally a good idea to have good unit-test coverage, it's *especially* important here.
You don't want to start your application every time you migrate a file to test it.

What you should watch out for is that your unit-tests not only read from the DB, but also write to it.
It's also recommended that you check the object attributes read from the DB,
as opposed to only making sure that you read *something*.

### Analysis
Read the page on [analysing your codebase](https://github.com/SchweizerischeBundesbahnen/hibernate_hbm2annotation/wiki/Analysis).

### Work Partitioning
We found that it's best to work on a package-by-package basis, having each worker choose
a package and migrate it entirely. It's good to plan this in a shared document,
so everyone can see what's being worked on.

## Migrating your first hbm-file
Choose your first file. Ideally a class that you know well.

### Options
There are some CLI options to run with `migrate.php`. The most important ones are:
```
--printWriteStats                       # tells you what the script did
--hbmFilter                             # lets you choose which file(s) to migrate
--migrateHbmToClassRegistration         # automatically registers your class
--addTransient                          # adds @Transient automatically
```
The full list can be found in [migrate.php](https://github.com/SchweizerischeBundesbahnen/hibernate_hbm2annotation/blob/master/migrate.php).

### The migration
When you have located the file of your choice, say `Customer.hbm.xml` we can start:

First, write a regex to match the path of your file.
```perl
Customer\.hbm\.xml
```

As a first command, run
```bash
$ php migrate.php --hbmFilter="Customer\.hbm\.xml" --printWriteStats
```

The script will print you the `hbm.xml`-files it processed, as well as a fraction for
each one. \
It might, for example print `/path/to/Customer.hbm.xml    11/11`.
This means that the script looked at, and understood all 11 of 11 nodes in your hbm.

The next step is to look for things the script knows it couldn't do. Run this in your codebase, which will tell you the Java files and line numbers that the script struggled with:
```bash
$ git diff --name-only | xargs grep -n -A1 "// TODO @HIB" | grep -vP "(:\d*:|--)"
com.example.db/src/com/example/db/Customer.java-129-  public CustomerType getCustomerType() {
com.example.db/src/com/example/db/base/AbstractIndexableBase.java-53-  public ObjectId getId() {
```

You'll have to go look at those lines and migrate them by hand.
While doing that, give the changed java files a quick once-over. \
If everything looks good, you can switch over the registration of the migrated classes \
from `addResource("Customer.hbm.xml")` or `addClass(Customer.class)`
to `addAnnotatedClass(Customer.class)`.

To do this automatically, you need to set the `$activatorFiles` variable correctly
in `config.php` \
and pass the `--migrateHbmToClassRegistration` argument. For further information [read this](https://github.com/SchweizerischeBundesbahnen/hibernate_hbm2annotation/blob/master/Hbm/RegistrationMigrator.php).

### Testing
Hibernate is perfectly capable happy running hbm and Annotations side-by-side in
different classes. You can now run your unit-tests.

### AttributeOverride
You might notice that the `@AttributeOverride`-annotations are missing.
To successfully generate them, you probably need to run two files that
are next to eachother in the class-hierarchy at the same time:
```bash
$ php migrate.php --hbmFilter="(Customer|Employee)\.hbm\.xml" --printWriteStats
```

This is because the script counts occurences of attributes to determine whether they
are overridden from the superclass or just missing or spelt in a way that we don't know.

## Repeat
After successfully migrating your first hbm file, you "just" repeat the process
for your entire codebase.

It's a good idea to occasionally run your application "for real" to see if the untested
parts work as expected.

Good luck.