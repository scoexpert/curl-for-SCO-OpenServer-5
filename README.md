# curl for SCO OpenServer 5

Download files over HTTP and HTTPS from the OpenServer command line. SCO Expert curl 8.24.0 includes OpenSSL 3.6.5, zlib 1.4 and the 3 December 2026 Mozilla CA bundle. You do not need a separate OpenSSL package.

**[Download curl 8.24.0](https://github.com/scoexpert/curl-for-SCO-OpenServer-5/releases/tag/v8.24.0)** · [Install and remove](INSTALL) · [Supported uses and limits](RESTRICTIONS.md)

## Before installing

This Class B build covers OpenServer 5.0.7 MP5 on x86, HTFS and the C locale. For verified HTTPS, first install and activate [SCO Expert entropyd 0.2](https://github.com/scoexpert/entropyd-for-SCO-OpenServer-5/releases/tag/v0.2) in automatic mode. Check its status from the console after every boot. Stock PRNGD can answer requests but falls outside the qualified TLS configuration.

Back up any local changes to curl or the CA files. The package upgrades Scoexpert:CURL 7.88.1. If you have Tachytelic:CURL, follow the [migration instructions](INSTALL) before installing. Preserve your existing SSL directory permissions.

## Install and check

Download the VOLs archive and SHA256SUMS from the release. Verify the digest on a trusted machine with `sha256sum -c SHA256SUMS`. Copy the verified archive to an empty directory on SCO. As root run

```sh
gunzip -c curl-8.24.0-vols.tar.gz | tar xf -
/etc/custom -i -z "`pwd`/curl-8.24.0-vols" -p Scoexpert:CURL
/etc/custom -v strict -p Scoexpert:CURL
```

As an ordinary user run `/usr/local/bin/curl -V`. The stock curl may appear first on PATH. See [the download example](RESTRICTIONS.md) for a verified HTTPS transfer.

- Keep each resulting file below 2 GiB, including existing bytes on resume. The maximum is 2,147,483,647 bytes.
- Use IPv4 and HTTP/1.x. HTTPS supports TLS 1.2 and 1.3. FTP and FTPS are outside the tested scope.
- Every start needs a responsive entropy service. For unattended work use an external timeout because curl's transfer timeout starts too late to cover a stalled entropy request.

## Earlier releases

[The 7.88.1 release](https://github.com/scoexpert/curl-for-SCO-OpenServer-5/releases/tag/v2.0.0) retains the standalone binary, CA bundle and earlier VOLs. Pin older downloads to that tag. The existing build scripts, prebuilt files, extras and VOLs in the repository belong to the earlier port. Use the release asset for 8.24.0.

See [component notices](LICENCES/LICENCE.NOTICES) for the terms that apply to this package. The archive includes the corresponding Mozilla certificate source.
