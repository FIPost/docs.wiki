Clone all of our repositories and place them in a directory called `fipost`.

```sh
# Zsh, Bash or Git Bash for Windows

mkdir fipost && cd fipost
git clone https://github.com/FIPost/docs.git
git clone https://github.com/FIPost/userservice.git
git clone https://github.com/FIPost/personeelsservice.git
git clone https://github.com/FIPost/locatieservice.git
git clone https://github.com/FIPost/pakketservice.git
git clone https://github.com/FIPost/ui.git
git clone https://github.com/FIPost/track-and-trace-ui.git
```

Run our entire microservice architecture in locally in `Docker`.
```sh
# bin/bash
sh docs/scripts/up-build-all.sh
```

Run all our entire microservice architecture in `Docker`.
```sh
# Powershell
No script yet.
```