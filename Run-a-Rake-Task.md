## Custom Rake Tasks
As we use Docker, you cannot simply call a `rake` task in the normal way (i.e. `rake populate:schools`).  

Instead, you will need to prefix the `rake` command with `docker-compose run web`.  

For example, if you wanted to call this [populate:schools](https://github.com/OperationCode/operationcode_backend/blob/master/lib/tasks/schools_from_yml.rake#L3) `rake` task in your local development environment, from the command line you would call:

```
docker-compose run web rake populate:schools
```

## Established Rake Tasks

There are a number of common `rake` tasks that have been aliased in the [Makefile](https://github.com/OperationCode/operationcode_backend/blob/master/Makefile).

For example, to migrate the database, instead of calling `docker-compose run web rake db:migrate`, you can call 

```
make db_migrate
```

You can find that alias, and many others, in the [Makefile](https://github.com/OperationCode/operationcode_backend/blob/master/Makefile).