Обновление репозиториев из организации **bmstu-iu8-cpp-sem-3**:

```sh
$ docker run -it fastide/alpine zsh

$ export GITHUB_ORG=bmstu-iu8-cpp-sem-3

# !!! genereate token with repo, user scopes: https://github.com/settings/tokens/new
$ export GITHUB_TOKEN=<token>

$ python -m pip install gitsome

$ gh configure
# Do you want to log in with a password [Y] or a personal access token [n]? [Y/n]: n
# Token:
# No feed url detected.
#  Calling gh events without an argument
#  displays the logged in user's news feed.
# Do you want gitsome to track your news feed? [Y/n]: n

# install hub
$ apk add groff util-linux
$ git clone \
  --config transfer.fsckobjects=false \
  --config receive.fsckobjects=false \
  --config fetch.fsckobjects=false \
  https://github.com/github/hub.git
$ cd hub && make install prefix=/usr/local && cd ..

$ git config --global hub.protocol https
$ git config --global user.name rusdevops
$ git config --global user.email rusdevops@gmail.com
$ git config --global credential.helper store

# install gmr
$ npm install -g git-run
$ ln -s `npm bin -g`/gr `npm bin -g`/gmr

$ gh search-repos "org:${GITHUB_ORG} in:name lab" | grep lab | awk '{ print $2 }' | xargs -n 1 hub clone
# hub api -X GET /user/repos | jq -r '.[] .full_name' | grep ${GITHUB_ORG} | grep lab | grep -v xx | xargs -n 1 hub clone
$ find . -type d -name "lab*" | grep -v "template" | xargs gmr +@${GITHUB_ORG}

$ gmr @${GITHUB_ORG} status
$ gmr @${GITHUB_ORG} git remote add template https://github.com/${GITHUB_ORG}/lab-xx-template.git
$ gmr @${GITHUB_ORG} git fetch template master 
$ gmr @${GITHUB_ORG} git rebase template/master 
$ gmr @${GITHUB_ORG} git push -f origin master
```

Последующие изменения:
```
$ export GITHUB_ORG=bmstu-iu8-cpp-sem-3
$ gmr @${GITHUB_ORG} clean -n
$ gmr @${GITHUB_ORG} clean -f
$ gmr @${GITHUB_ORG} git pull origin master 
$ gmr @${GITHUB_ORG} git fetch template master 
$ gmr @${GITHUB_ORG} git rebase template/master 
$ gmr @${GITHUB_ORG} git push -f origin master
```