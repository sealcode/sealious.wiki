It's recommended to set up [Node Version Manager](https://github.com/creationix/nvm) first. With NVM you don't need root privileges to install NPM packages and have your development environment separated in home directory.

Then, run the `dev-setup.sh` file from the root of 'next' branch in Sealious/sealious repository:

[Download .sh file](https://github.com/Sealious/sealious/blob/alpha/dev-setup.sh)
or use this one-liner:
```bash
curl https://raw.githubusercontent.com/Sealious/sealious/alpha/dev-setup.sh | sh
```

In case you decided not to use NVM, it's recommended to set up your environment so you [don't need sudo to `npm install` packages](http://stackoverflow.com/questions/22152162/npm-cannot-install-dependencies-attempt-to-unlock-something-which-hasnt-been/25855403#25855403) 