# Embedding native prebuilt libraries into SPM packages for Android

This article describes how to use native prebuilt libraries with the Swift toolchain for Android. An example of such a library is the sqlite3 library, which is required for using the GRDB.swift and SQLite.swift libraries.

There are two ways to use native libraries in SPM projects:
1. The .systemLibrary target
2. The .binaryTarget target

The scd build tool from the Swift toolchain for Android supports both methods and automatically embeds all required dynamic libraries into the resulting Android archive.