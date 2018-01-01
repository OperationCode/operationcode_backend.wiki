## Run One Specific Test

During development, often times you need to run just one test file.  The template for this call is:  

```
docker-compose run web bin/rails test test/path_to_test_file_in_test_directory
```

For example, to run the [users_controller_test.rb](https://github.com/OperationCode/operationcode_backend/blob/master/test/controllers/api/v1/users_controller_test.rb) you would call:

```
docker-compose run web bin/rails test test/controllers/api/v1/users_controller_test.rb
```

This can be scoped further (i.e. running one test, or a block of tests).  For example, to run just one test within a test file, append a `:` and _line number_ of where the **test** block begins:

```
docker-compose run web bin/rails test test/controllers/api/v1/users_controller_test.rb:24
```

## Run Entire Test Suite

To run the entire test suite, you will simply call:

```
make test
```


_**Note:** Docker needs to be running in all cases._