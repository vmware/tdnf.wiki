# Repo Configuration

The config file resides in `/etc/yum.repos.d` unless otherwise configured. A typical repo file looks like this:
```
[photon-release]
name=VMware Photon Linux $releasever ($basearch)
baseurl=https://packages.vmware.com/photon/$releasever/photon_release_$releasever_$basearch
gpgkey=file:///etc/pki/rpm-gpg/VMWARE-RPM-GPG-KEY
gpgcheck=1
enabled=1
skip_if_unavailable=True
```

There can be multiple repositories configured in one repo config file, each one in its own section with their id (`photon-release` in the example above).

## baseurl
Type: **string**

Default: none

The base url for the repository. This points to the location where the `repodata` reside. Allowed protocols are `http:`, `https:`, `ftp:`, `ftps:` and `file:`.

The URL can contain the variables `$releasever` and `$basearch`, which refer to the current release of the distribution (for example `4.0`), and the architecture (for example `x86_64` or `aarch64`).

## enabled
Type: **boolean**

Default: `false`

Whether the repo is enabled. This can be overridden with the `--disablerepo`, `--enablerepo`, `--repoid` options on the command line.

## gpgcheck
Type: **boolean**

Default: `true`
 
Whether to check packages for their gpg signature. If enabled, `gpgkey` needs to be set.

## gpgkey
Type: **list**

Default: none

A list of URLs to the gpg keys. These will be downloaded if they are not on the system already. For URLs, allowed protocols are `http:`, `https:`, `ftp:`, `ftps:` and `file:`.
