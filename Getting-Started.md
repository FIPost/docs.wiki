Clone all of our repositories and place them in a directory called `fipost`.

```sh
# Zsh, Bash or Git Bash for Windows

mkdir fipost && cd fipost
git clone https://github.com/FIPost/docs.git
git clone https://github.com/FIPost/personeelsservice.git
git clone https://github.com/FIPost/locatieservice.git
git clone https://github.com/FIPost/pakketservice.git
git clone https://github.com/FIPost/ui.git
```

Create the `docker network`.
```sh
docker network create ipost-network
```

Run the Shell script. You can find the source code of our script [here].(https://github.com/FIPost/docs/blob/master/scripts/up-build-all.sh)
```sh
# bin/bash
sh docs/scripts/up-build-all.sh
```