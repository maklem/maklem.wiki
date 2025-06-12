# Motivation

Several years ago I bought a [cubietruck](http://cubieboard.org/tag/cubietruck/),
a tiny computer board like [Raspberry Pi](https://www.raspberrypi.com/),
but with VGA output (which my external screen had at that time).
By now I own an iPad. And I'd like to use it for development.
However computation intensive operations (like compiling) are discouraged by Apple. [^?]

So why not move the computations to a remote machine? There is no VS-Code for iPad, but there is [code-server](https://github.com/coder/code-server)

**Conclusion:** Works after a few manual installation steps. Works, but slowly, but works! Consider using more powerful hardware (Maybe a Pi5?)

# Prequisites

## Node 20.x

Preferably installed with a package manager. As it is not available on the armbian repositories, I use the packages from [nodesource](https://github.com/nodesource/distributions)

```sh
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install -y nodejs
```
## NPM User-global (recommended, optional)

The [installation instructions](https://coder.com/docs/code-server/npm#ubuntu-debian) suggest installing code-server to the global node namespace.
To cleanly separate installations, one can overwrite the "global" repository to a local directory (like python venv). ([source](https://www.johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/))

Assuming we want to run code-server as user `codeserver` with everything installed within its home directory, we run:
```sh
cat <<EOF > ~/.npmrc
prefix=/home/codeserver/npm-user-global
EOF

cat <<EOF > ~/.bashrc
NPM_PACKAGES=/home/codeserver/npm-user-global
NODE_PATH="$NPM_PACKAGES/lib/node_modules:$NODE_PATH"
PATH="$NPM_PACKAGES/bin:$PATH"
EOF

cat << EOF >> ~/.bash_profile
source ~/.bashrc
EOF
```

# Workaround Install Skript

I run into issues installing code-server via npm. As workaround I found one can install packages with the `--ignore-scripts` flag, and run it's steps manually. Additionally `kerberos` seems broken, and not needed within my setup.

```bash
npm install --global @mapbox/node-pre-gyp
npm install code-server --global --loglevel verbose --ignore-scripts

cd ~/npm-user-global/lib/node_modules/code-server/
npm rebuild argon2 --loglevel verbose

cd ~/npm-user-global/lib/node_modules/code-server/lib/vscode
# remove "kerberos" from package.json
npm install --loglevel verbose
```

# Known Issues

## gssapi/gssapi.h (workaround)

Needed by `~/npm-user-global/lib/node_modules/code-server/lib/vscode/node_modules/kerberos`

Workaround: remove dependency entry in `~/npm-user-global/lib/node_modules/code-server/lib/vscode/package.json`


# Resources
* https://www.johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/
* https://coder.com/docs/code-server/npm#ubuntu-debian
