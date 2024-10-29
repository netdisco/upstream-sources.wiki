NB: all data in the same file `manufacturer.sql`.

1. Download the three files from here: https://regauth.standards.ieee.org/standards-ra-web/pub/view.html#registries
1. Run `netdisco:bin/ieee-oui-import`
1. Dump the data: `pg_dump -Fp -axO -t manufacturer snapshots > ~/tmp/manufacturer.sql`
1. Delete cruft at top and bottom of the data.
1. Add the following header:
   ```
   DELETE FROM "manufacturer";
   COPY "manufacturer" ("company", "abbrev", "base", "bits", "first", "last", "range") FROM STDIN;
   ```  

1. Download from here: https://www.iana.org/assignments/enterprise-numbers.txt
1. Run `netdisco:bin/ieee-enterprise-import`
1. Dump the data: `pg_dump -Fp -axO -t enterprise snapshots > ~/tmp/enterprise.sql`
1. Delete cruft at top and bottom of the data.
1. Add the following header:
   ```
   DELETE FROM "enterprise";
   COPY "enterprise" ("enterprise_number", "organization") FROM STDIN;
   ```  