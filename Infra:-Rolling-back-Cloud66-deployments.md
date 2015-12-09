You can roll back to any previous deployment via the Cloud66 UI.

![](https://raw.githubusercontent.com/Safecast/safecastapi/master/doc/rollback.png)

Note that this only reverts the code base so if database migrations also need to be rolled back you'll need to handle that manually either via a restore from backup or by running the migration directly from an app instance.