# Common command line options

## --allowerasing

Allow removing of packages when resolving.

## --assumeyes, -y

Answer `y` (yes) yo all questions, for non-interactive invocations of tdnf.

## --best

Insist on installing the latest version of a package when upgrading. Fail if that is not possible. Otherwise, tdnf would use the next best version.

## --cacheonly, -C

Do not download metadata and use the cached metadata instead, even if expired.

## --config [file], -c [file]

Use an alternative configuration file.

## --disablerepo=[pattern]

Disable one or more repositories. Can be set to a `repoid` or a pattern. Can be used together with `--enablerepo`, but is mutually exclusive with `--repo`/`--repoid`. For example: `tdnf --disablerepo=* --enablerepo=photon list`.

## --enablerepo=[pattern]

Enable one or more repositories. Can be set to a `repoid` or a pattern. See above for `--disablerepo`. Mutually exclusive with `--repo`/`--repoid`.


