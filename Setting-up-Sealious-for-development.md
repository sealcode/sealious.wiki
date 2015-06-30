First of all, it's recommended to set up your environment so you [don't need sudo to `npm install` packages](http://stackoverflow.com/questions/22152162/npm-cannot-install-dependencies-attempt-to-unlock-something-which-hasnt-been/25855403#25855403)
```bash
#!/bin/bash
mkdir Sealious
git clone https://github.com/Sealious/Sealious.git
git clone https://github.com/Sealious/sealious-www-server
git clone https://github.com/Sealious/sealious-example-app
cd sealious-www-server
npm install
npm link .
cd ../sealious
npm install 
npm link .
cd ../sealious-example-app
npm link sealious
npm link sealious-www-server
npm install
```

[Download .sh file](https://github.com/Sealious/Sealious/blob/master/dev-setup.sh)