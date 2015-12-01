First of all, it's recommended to set up your environment so you [don't need sudo to `npm install` packages](http://stackoverflow.com/questions/22152162/npm-cannot-install-dependencies-attempt-to-unlock-something-which-hasnt-been/25855403#25855403)

The setup is pretty lengthy, but we've prepared a short-cut for you:
```bash
curl https://raw.githubusercontent.com/Sealious/Sealious/next/dev-setup.sh | bash
```

Running the above line is equivalent to calling:

```bash
#!/bin/sh

(git clone --depth 100 https://github.com/Sealious/Sealious.git) &
(git clone https://github.com/Sealious/sealious-www-server.git) &
(git clone https://github.com/Sealious/sealious-channel-rest.git) &

wait

(
        cd Sealious;
        npm install && npm link;

        cd ../sealious-www-server;

        npm install;
        npm link sealious;
        npm link;

        cd ../sealious-channel-rest;

        npm install;
        npm link sealious;
        npm link sealious-www-server;
        npm link;
) &
(git clone  https://github.com/Sealious/hello-world.git)&


wait;

cd hello-world
npm link sealious;
npm link sealious-www-server;
npm link sealious-channel-rest;


```

[Download .sh file](https://github.com/Sealious/Sealious/blob/dev/dev-setup.sh)
or use one line command
```bash
curl https://raw.githubusercontent.com/Sealious/Sealious/dev/dev-setup.sh | bash
```