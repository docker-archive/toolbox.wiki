![Image](https://cloud.githubusercontent.com/assets/251292/11171634/401f9ad4-8bf5-11e5-99a4-bd2313a24002.png)

### [Download Here](https://s3.eu-central-1.amazonaws.com/docker-toolbox-demopack/DockerToolbox-dockercon-demopack-edition-1.9.0d.pkg)

The Docker Toolbox DockerCon EU 2015 Demo Pack edition is a standard release of Docker Toolbox `1.9.0d` that also includes support for hardware with Docker Content Trust. It installs two additional binaries:
- `docker-x`, docker experimental
- `notary`

## Using the Docker Toolbox Demo Pack Edition

#### Set up a Docker Environment

First, set up a Docker Environment. The easiest way to do this is using the `Docker Quickstart Terminal` applet bundled with the Toolbox.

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