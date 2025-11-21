# ssh reminder stuff

After generating an ssh key to use with github,
and copying its .pub into github...

don't forget--
Add that key's location to the ssh config (not the public .pub key file-- that one gets uploaded to the SSH keys section on github.com, but rather, we point our .ssh config to the private key file, so that the local computer knows to match the private key to the public one, when communicating with github via terminal commands):


`nano ~/.ssh/config`

Add this:
```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/<nameOfFile>
```