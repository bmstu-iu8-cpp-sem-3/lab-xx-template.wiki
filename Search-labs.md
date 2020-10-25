```sh
$ export GITHUB_ORG=bmstu-iu8-34-cpp-2018
$ repos=$(gh search-repos "org:${GITHUB_ORG} in:name lab" | grep lab | awk '{print $2}')
$ usernames=$(echo ${repos} | awk -F/ '{print $2}' | awk -F- '{print $NF}' | sort | uniq)
$ echo $usernames | xargs -n 1 -I {} gh search-repos "user:{} in:name lab" 2>/dev/null
```