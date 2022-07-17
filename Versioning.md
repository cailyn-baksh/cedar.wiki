Versions are in the form `MAJOR.MINOR.REVISION`. Version numbers are to be interpreted as three separate integers (i.e. 1.14.0 > 1.8.1)

Major versions are for major breaking changes. There is no compatibility between different major versions. Likewise, major versions are guaranteed to be backwards compatible with other releases that have the same major version. Ex. code written for version 1.0.0 will work with library release 1.8.2, but will not compile with version 2.0.1.

Minor versions are for small changes that retain backwards compatibility. Ex. code written for version 1.2.3 will work with library version 1.6.1, but code written for version 1.6.1 will not work with library version 1.2.3.

Revisions are for changes that correct library behaviour (bug fixes). This means that revisions have full compatibility (both backwards and forwards). Revisions shouldn't change documentation; instead they should modify the code to align with the documentation. Ex. code written for version 2.2.3 will work with library version 2.2.7, and code written for version 2.2.7 will work with library version 2.2.3.