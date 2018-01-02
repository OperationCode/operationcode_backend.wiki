We use [Apiary](https://apiary.io/) for our API documentation, API mocking server, etc.

The API blueprint file is located at [/operationcode_backend/apiary.apib](https://github.com/OperationCode/operationcode_backend/blob/master/apiary.apib), and our live API documentation itself is located at http://docs.operationcodeapi.apiary.io/

Please ensure that any PRs that change the behavior of the API are updated in the documentation as well. To do so:

- Create a free account at [apiary.io](https://apiary.io/)
- Make your additions in the repository's `apiary.apib` file in your text editor
- The API endpoints are alphabetized (first by `model`, then by `action`) - all additions should be placed accordingly
- Cut & paste the *whole* file into [the apiary editor](https://help.apiary.io/tools/apiary-editor/) to confirm that all of these changes do not create any **semantic issues**
- Repeat until there are no semantic errors
- Commit the `apiary.apib` file as part of a normal commit in your pull request

