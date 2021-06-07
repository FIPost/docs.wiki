# Archive sprint in docs repository.
Prerequisites:
- Should have cloned `FIPost/docs` locally.
- Should have a working deployed `microk8s environment` as described on [this page](https://github.com/FIPost/docs/wiki/Setting-up-Microk8s).

## Step 1
Go to the folder deployments.

```sh
cd docs/deployments
```

## Step 2
Copy the deployment files from the server.

```sh
scp -r {username}@{ipaddress or domain name}:{server folder where yaml's are stored} .
```

#### Example
```sh
scp -r ubuntu@fipost.nl:/home/ubuntu/kube_config .
```

## Step 3
Rename the folder to the current sprint. In this example `sprint-4` is used.
```sh
mv kube_config sprint-4
```

## Step 4
Add, commit and push the changes.

```sh
git add .
```

```sh
git commit -m "sprint-4"
```

```sh
git push
```