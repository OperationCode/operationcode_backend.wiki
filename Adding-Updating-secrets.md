Make sure you have [set up your workstation to access our Kubernetes Cluster](https://github.com/OperationCode/operationcode_infra/blob/master/SETUP.md).

(NOTE - yes, we are currently using Kubernetes secrets as our secrets management tool.  Our etcd cluster is encrypted to give us some more security.  We are also looking at other secrets management options)

Run this command to get a yaml output of the current backend-secrets file:

```
$ kubectl get secret backend-secrets -n operationcode -o yaml
```

Copy the output from that command.

Create a new yaml file on your workstation (i.e. new_backend_secrets.yml), then paste the output from the earlier command into that file.

Now, remove these attributes from the file (they are either time based or reflecting state)
* creationTimestamp, 
* resourceVersion, 
* uid
* annotations (full annotations block)

Now take whatever secret string you need to either add or update and encode it in base64.  You can do get the base 64 encoding string on a mac with this command

```
$ echo -n 'string_to_encode' | openssl base64
```

Now, take that encoded string and add it to the appropriate place in the file.

Save the file.

Now run this command

```
$ kubectl replace -f new_backend_secrets.yml -n operationcode
```

Now, delete all the backend pods (Do not fret!  They will come back on their own!)

```
$ kubectl delete pods -l app=operationcode-backend -n operationcode
```

Now run this command to list the pods - you should see the recently terminated pods, as well as the new pods coming up.

```
$ kubectl get pods -n operationcode
```