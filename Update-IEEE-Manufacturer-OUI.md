1. Download the three files from here: https://regauth.standards.ieee.org/standards-ra-web/pub/view.html#registries
1. Run `netdisco:bin/ieee-oui-import`
1. Dump the data: `pg_dump -Fp -axO -t manufacturer snapshots > ~/tmp/manufacturer.sql`
1. Delete cruft at top and bottom of the data.
1. Add the following header:
   ```
   DELETE FROM "manufacturer";
   COPY "manufacturer" ("company", "abbrev", "base", "bits", "first", "last", "range") FROM STDIN;
   ```  
