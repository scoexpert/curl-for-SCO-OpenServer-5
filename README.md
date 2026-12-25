# curl 8.24.0 for SCO OpenServer 5

**Modern curl, with TLS 1.3, on SCO OpenServer 5.0.5, 5.0.6 and 5.0.7.**

```
$ /usr/local/bin/curl -V
curl 8.24.0 (i686-pc-sco3.2v5) libcurl/8.24.0 OpenSSL/3.6.5 zlib/1.4
Protocols: file ftp ftps http https
Features: alt-svc HSTS HTTPS-proxy libz SSL threadsafe UnixSockets
```

Your OpenServer machine can talk to today's web again: call APIs, download from
GitHub, send files over HTTPS and check certificates properly.

**[Download curl 8.24.0](https://github.com/scoexpert/curl-for-SCO-OpenServer-5/releases/tag/v8.24.0a)** · [Install it](#install) · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Why this one is special

curl 8 requires 64-bit data types, and for a long time that looked like the end
of the road for OpenServer. The page for our previous release said that 7.88.1
was the last version that could run here.

It wasn't. We built a new cross-compilation toolchain, hosted on Linux and
targeting OpenServer 5, and used it to compile curl 8.24.0 in full, together
with OpenSSL 3.6.5 and zlib 1.4.

What you get:

- **TLS 1.3 and TLS 1.2**, including post-quantum key exchange (X25519MLKEM768)
  with servers that support it
- **HTTP, HTTPS, FTP and FTPS**
- **Real certificate checking**, using Mozilla's CA list of 3 December 2026
- **One self-contained program.** OpenSSL and zlib are built in, so there are no
  extra libraries to install
- **A native package** that installs, verifies, upgrades and removes with
  OpenServer's own `custom`
- **No interference with SCO's curl**, which stays where it is in `/usr/bin`

The same program passes 73 out of 73 checks on each of two OpenServer 5.0.7
machines. They cover downloads, uploads, redirects, TLS and FTP, and make sure
that expired, mismatched and untrusted certificates are refused.

## Before you install

curl needs a source of random numbers, supplied by a small service that listens
on `/etc/egd-pool`. OpenServer 5.0.7 with Maintenance Pack 5 includes one, called
PRNGD. To see whether yours is there:

```sh
ls -l /etc/egd-pool
```

If it is missing or not running, curl stops with exit status 2. On 5.0.7 you can
also use our replacement,
[entropyd](https://github.com/scoexpert/entropyd-for-SCO-OpenServer-5), which we
recommend for machines that make a lot of secure connections.

## Install

Download `curl-8.24.0a-vols.tar.gz` from the
[release page](https://github.com/scoexpert/curl-for-SCO-OpenServer-5/releases/tag/v8.24.0a)
and copy it to your OpenServer machine. Then, as root:

```sh
gunzip -c curl-8.24.0a-vols.tar.gz | tar xf -
/etc/custom -i -z `pwd`/curl-8.24.0a-vols -p Scoexpert:CURL
```

OpenServer 5.0.5 has no `gunzip`. Unpack the file on another machine first, or
install [our gzip](https://github.com/scoexpert/Gzip-1.13-for-SCO-OpenServer-5).

Check that it works:

```sh
/etc/custom -v strict -p Scoexpert:CURL
/usr/local/bin/curl -V
/usr/local/bin/curl -sS -o /dev/null -w '%{http_code}\n' https://curl.se/
```

The last command should print `200`.

Use the full path, `/usr/local/bin/curl`, or put `/usr/local/bin` first in your
`PATH`. Otherwise you may get SCO's older curl.

### Upgrading

- **From our 7.88.1 or 8.24.0 package:** use the same install command. If
  `custom` asks you to confirm the upgrade, choose `i`.
- **From the older `Tachytelic:CURL` package:** copy the new package to the
  machine first, then remove the old one with
  `/etc/custom -p Tachytelic:CURL -r` and install.
- **From a copy you installed by hand:** the package won't overwrite a curl it
  didn't install, although `custom` still says the installation is complete. Move
  your copy aside first, then install:
  `mv /usr/local/bin/curl /usr/local/bin/curl-old`

If you have added your own certificates to the CA file, save a copy first.

### Python and OpenSSL

The package also makes its CA list available at `/usr/local/ssl/cert.pem` and
`/usr/local/etc/ssl/cert.pem`, where our Python packages and OpenSSL look for
it. A file or link you already have there is left alone.

If Python can check certificates as root but not as an ordinary user, those
directories are probably closed to other users. [INSTALL](INSTALL) has the fix.

### Removing it

```sh
/etc/custom -p Scoexpert:CURL -r
```

## Good to know

- Keep each file below 2 GB.
- Connections use IPv4 and HTTP/1.1. IPv6 and HTTP/2 are not included.
- In unattended scripts, run curl under a separate time limit. `--max-time` does
  not cover the moment at start-up when curl waits for random numbers.
- `/usr/local/bin/curl --help all` lists every option.

## Older versions

[curl 7.88.1](https://github.com/scoexpert/curl-for-SCO-OpenServer-5/releases/tag/v2.0.0)
is still available, including as a single standalone binary. The build script
and the files in `prebuilt`, `extras` and `vols` in this repository belong to
that version.

## Licences

curl, OpenSSL, zlib and the Mozilla CA list each keep their own licence. See the
[notices](LICENCES/LICENCE.NOTICES).

## See also

If you're keeping a SCO OpenServer 5 machine alive, have a look at the
[SCO OpenServer 5 binaries page](https://scoexpert.com/guides/sco-openserver-5-binaries/)
for more software built for it, including OpenSSH, Python, rsync, bash and
PostgreSQL, along with notes on running these systems day to day.
