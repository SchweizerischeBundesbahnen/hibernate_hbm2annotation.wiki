# Home
Welcome to the hibernate_hbm2annotation wiki!
This Wiki contains useful information about how to use the PHP Script in this repository.

# How to migrate
There are several steps to a successful hbm2annotation-migration.
These steps worked well for us and our codebase, but your mileage may vary.

## Preparation
First, copy the `config.dist.php` file into `config.php` and change `$rootFilePath` to the path of your codebase.
This needs to be in the format of your platform i.E. `"C:\\code\\myproject"` for Windows.o

Optionally (for better performance) you can specify where your `.hbm.xml`-files are in the `$bundles` array. This means we don't need to search the entire codebase, but rather a small subset.

## Analysis
A good first step is run `analysis.php`. This will give you an understanding of your codebase and will allow you to gauge the effort required for the migration. Simply execute
```{bash}
php analysis.php
```

This will take a while because we discover where your `.hbm.xml`-files are and then read them.
When done, you'll get an output similar to this:

The types that have a large amount of occurrences (~50+) we've automated as much as reasonably possible.

```{text}
id                 380
property           3911
component          61
version            149
many-to-one        92
key                193
one-to-many        152
filter             9
set                151
many-to-many       15
element            23
discriminator      7
subclass           95
properties         3
index              1
list               7
subselect          11
composite-id       13
bag                35
list-index         6
composite-element  3
one-to-one         2
property_formula   16
```