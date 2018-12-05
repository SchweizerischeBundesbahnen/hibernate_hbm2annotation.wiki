# Analysis
A good first step is run `analysis.php`. This will give you an understanding of your codebase and will allow you to gauge the effort required for the migration. Simply execute
```bash
$ php analyse.php
```

This will take a while because we discover where your `.hbm.xml`-files are and then read them.
When done, you'll get an output similar to this:

The types that have a large amount of occurrences (~50+) we've automated as much as reasonably possible.

```{text}
    ..........
	
	[list-index] => Array
        (
            [...TaxiAnordnung.hbm.xml] => 1
            [...TaxiTagesgruppe.hbm.xml] => 3
            [...UmleitungsRegel.hbm.xml] => 2
        )

    [composite-element] => Array
        (
            [...TaxiFahrplanperiode.hbm.xml] => 1
            [...UmleitungsRegel.hbm.xml] => 2
        )

    [one-to-one] => Array
        (
            [...TaxiLeistungspunkt.hbm.xml] => 1
            [...TaxiSyfaTeilstrecke.hbm.xml] => 1
        )

    [property_formula] => Array
        (
            [...Betriebspunkt.hbm.xml] => 2
            [...BetriebspunktInfo.hbm.xml] => 3
            [...BetriebspunktZuordnungImpl.hbm.xml] => 2
            [...LSCodepunkt.hbm.xml] => 2
            [...Signal.hbm.xml] => 1
            [...WeicheKreuzung.hbm.xml] => 2
            [...Wahlstreckenabschnitt.hbm.xml] => 2
            [...IltisElementImpl.hbm.xml] => 1
        )

)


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

You can use those informations to plan the ammount of work / manual work