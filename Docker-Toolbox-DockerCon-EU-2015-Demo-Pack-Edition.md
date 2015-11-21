![Image](https://cloud.githubusercontent.com/assets/251292/11171634/401f9ad4-8bf5-11e5-99a4-bd2313a24002.png)

## Installing (Mac OS X Only)

- Install the [Docker Toolbox](https://github.com/docker/toolbox/releases/latest)
- [Download the Demo Pack Here](https://github.com/docker/toolbox/releases/download/v1.9.1/DockerToolbox-dockercon-demopack.pkg)

The demo pack installs two additional binaries:

1. `docker-x`, docker experimental
2. `notary`

## Using the Docker Toolbox Demo Pack

#### Set up a Docker Environment

First, set up a Docker Environment. The easiest way to do this is using the `Docker Quickstart Terminal` applet bundled with the Docker Toolbox.

#### Simple Docker Push Signing Example

```
export DOCKER_CONTENT_TRUST=1
docker-x pull alpine
docker-x tag alpine <username>/alpine:latest
docker-x push <username>/alpine:latest
# you should be prompted to touch the yubikey and to create a password
```

#### Generating a new key inside of your YubiKey

```
notary key generate
```

#### Listing keys inside of your YubiKey
```
notary key list
```

#### More Information

View the official Docker Content Trust [docs](http://docs.docker.com/engine/security/trust/content_trust/)

## Uninstalling the additional demo pack content

```
rm -r /usr/local/docker-experimental
rm /usr/local/bin/docker-x
rm /usr/local/bin/notary
```