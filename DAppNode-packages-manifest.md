(Work in Progress)

# DNP Manifest v1

This document describes the DAppNode packages manifest and the different fields stored in JSON format.

## Manifest fields description

* `name` Name of the DApp Package. It should follow the ENS domain naming format. For more information, check the [ENS documentation](https://docs.ens.domains/en/latest/introduction.html).

* `version` The version of the package. It must follow the [semver](https://semver.org/) semantic versioning.

* `description` Short description of the package.

* `avatar` IPFS path of an avatar or logo for the package. The recommended size is 640x640px with transparent background.

* `type` Type of the package. It can be  _service_ or _library_.

* `image` Object which describes the docker image that contains the DApp.
  * `path` Name of the XZ tarball to save the docker image to. It is recommended to follow the format: `name_version.tar.xz`.
  * `hash` IPFS hash which contains the docker image tarball.
  * `size` Size in bytes of the tarball. With this field the DApp Manager has an expected size to validate with.
  * `ports` Exposed ports of the service(s). Check docker compose as a syntax reference.
  * `volumes` Data volumes to store local data in. Check docker compose as a reference.
  * `external_vol`
* `author` Name of the author. Also email, github or twitter user, etc.
* `keywords` Tags or categories of the app.
* `homepage`
  * `homepage` 
* `repository`
  * `type`
  * `url`
* `bugs`
  * `url`
* `license`
* `dependencies`

## Complete example

```


```
