### creating a snapshot

to create a snapshot you can use the artisan command:
```code
php artisan backup:run-custom {name}
```

this will then take a snapshot of the database, this will be stored inside a zip file and can be found "storage/app/private/Laravel", inside this zip you can find the SQL file that contains the whole DB.  
the name is optional, when not given it will be the current timestamp -4 hours.

### restoring a snapshot

to restore to a snapshot you can use the following artisan command:
```code
php artisan backup:restore-custom {name}
```

this will set the DB back to when this snapshot was made, all unsaved data will be removed!  
when trying to restore a snapshot that wasn't given a name, you can just use the timestamp.