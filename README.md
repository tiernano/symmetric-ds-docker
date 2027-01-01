Quick and easy SymmetricsDS Docker container...


[![](https://images.microbadger.com/badges/image/tiernano/symmetricds.svg)](https://microbadger.com/images/tiernano/symmetricds "Get your own image badge on microbadger.com")

[![](https://images.microbadger.com/badges/version/tiernano/symmetricds.svg)](https://microbadger.com/images/tiernano/symmetricds "Get your own version badge on microbadger.com")

## Upgrading from 3.15

SymmetricDS 3.18 upgrades its database tables by itself, so back up the database first. It also needs changes in your `conf` folder, or it will run without writing `symmetric.log`:

1. Stop the container and back up `conf`, `engines` and `security`.
2. Copy `logback.xml` and `sym_service.conf` from the new image into `conf`, and redo any changes you had made to `log4j2.xml` or `sym_service.conf`. Keep `instance.uuid`.
3. Delete the old `log4j2*.xml` files.

If you use an H2 database, read the upgrade notes in the [user guide](https://symmetricds.sourceforge.net/doc/3.18/html/user-guide.html) first.
