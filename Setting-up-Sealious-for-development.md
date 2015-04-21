First of all, it's recommended to set up your environment so you [don't need sudo to `npm install` packages](http://stackoverflow.com/questions/22152162/npm-cannot-install-dependencies-attempt-to-unlock-something-which-hasnt-been/25855403#25855403)
```bash
#!/bin/bash
mkdir Sealious
git clone https://github.com/Sealious/Sealious.git
git clone https://github.com/Sealious/sealious-base-chips
git clone https://github.com/Sealious/sealious-example-app
cd sealious-base-chips
git checkout dev
npm install .
npm link .
cd ../Sealious
git checkout dev
npm link sealious-base-chips
npm install .
npm link .
cd ../sealious-example-app
npm link sealious
npm install
```

[Download .sh file](https://github.com/Sealious/Sealious/blob/master/dev-setup.sh)