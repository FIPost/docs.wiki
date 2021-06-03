# Archive sprint in docs repository.

Go to the folder deployments
```sh
cd docs/deployments
```

Copy the server config
```sh
scp -r ubuntu@fipost.nl:/home/ubuntu/kube_config .
```

Rename the folder to the current sprint
```sh
mv kube_config sprint-4
```

```sh
git add .
```

```sh
git commit -m "sprint-4"
```

```sh
git push
```