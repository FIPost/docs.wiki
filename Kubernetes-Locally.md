# Run Kubernetes locally.
First you need to get your LAN IP address

```sh
# macOS
ifconfig | grep "inet " | grep -Fv 127.0.0.1 | awk '{print $2}' 
```

Example response:
```sh
192.168.1.74
```

For this example we'll use `http://192.168.1.74` as an example, but
you will have to change this value with your IP.


### Build the UI
```sh
docker build -t ui --build-arg VUE_APPURL=http://192.168.1.74 --build-arg VUE_APP_APIGATEWAY=http://192.168.1.74:8123 .
```
```sh
docker run -p 8080:80 --name ui-app ui
```

### Build the gateway
Copy and paste `appsettings.json and rename it to appsettings.LocalKubernetes.json`

Set the following values.
```json
"PackageApiUrl": "http://192.168.1.74:5001",
"LocationApiUrl": "http://192.168.1.74:5002",
"PersonApiUrl": "http://192.168.1.74:5003"
```

Build the image with build-arg `BUILD_ENV` as defined in the Dockerfile.
Set this variable to `LocalKubernetes` to use `appsettings.LocalKubernetes.json`.
```sh
docker build -t gateway --build-arg BUILD_ENV=LocalKubernetes

```


### Build the others


