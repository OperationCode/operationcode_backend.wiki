## How to use RuboCop

[RuboCop](https://github.com/bbatsov/rubocop) is a Ruby static code analyzer. Out of the box it will enforce many of the guidelines outlined in the community [Ruby Style Guide](https://github.com/bbatsov/ruby-style-guide).

To run it locally with Docker, you will call `make rubocop`.  This will list out any offenses that need to be addressed, before a pull request can be merged to production.  

By default, it will be ran as part of the `make test` command.

## How to auto-correct offending files for a cop

Some of RuboCop's cops offer an _auto-correct_ option.  Here are the steps to implement that feature, for a given cop.

For this example, we'll use the **Style/StringLiterals** style cop.

1. Confirm that the cop is present in the `.rubocop_todo.yml` file
2. In the `.rubocop_todo.yml` file, confirm that the cop supports `--auto-correct`
3. Remove the entire cop from the `.rubocop_todo.yml` file.  Here is a [sample implementation of that](https://github.com/OperationCode/operationcode_backend/pull/352/commits/9d9b3373505b2857236522cc84e43a220ba4a262).
4. With Docker running, run the `make rubocop_auto_correct` command
5. Verify the accuracy of all of the changes before committing the code to GitHub