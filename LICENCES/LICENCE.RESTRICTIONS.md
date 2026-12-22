# SCO Expert curl 8.24.0 with OpenSSL 3.6.5 and zlib 1.4

**Class B on OpenServer 5.0.7 MP5, HTFS, C locale.** Use /usr/local/bin/curl explicitly. The stock /usr/bin/curl can appear first on PATH. Check the version with /usr/local/bin/curl -V.

## Supported scope

Use ordinary IPv4 HTTP/1.0 and HTTP/1.1 transfers, verified HTTPS with TLS 1.2 or 1.3, and local file URLs. For unattended HTTPS downloads restrict both the initial URL and redirects to HTTPS. For example, use a new output file and replace the example URL.

    /usr/local/bin/curl -q --fail --location --proto '=https' --proto-redir '=https' \
      --max-filesize 2147483647 --max-time 120 -o download.part https://example.com/

Only use the output after a successful exit and any required integrity checks. Use an external watchdog as described below. Do not disable certificate checks. Plain HTTP has no transport security.

**Hard file limit of 2 GiB minus one byte (2,147,483,647 bytes).** Keep the entire resulting file below 2 GiB, including any existing bytes on resume. The example limits the transfer size. It cannot check the available disk space or the final size of an appended file. A declared 2 GiB response is refused with status 63 when this option is set. An interrupted transfer can leave a partial file. Dates are limited by signed 32-bit time through 19 January 2038.

FTP and FTPS are compiled in but outside this qualification. Do not use plain FTP for credentials. Proxy operation, client certificates, parallel transfers and unattended retries of non-idempotent requests are outside scope. No IPv6 or HTTP/2. The supported TLS behaviour applies only to the linked client. Updating a separate OpenSSL package does not update curl.

## Entropy and recovery

For TLS require a verified SCO Expert entropyd 0.2 provider in automatic mode on /etc/egd-pool. Installing it alone does not select it. From the console check /usr/local/sbin/entropyd-provider status after boot, provider changes and recovery. Require status 0, active and configured entropyd and a positive count. A count alone establishes availability only. Keep clients stopped across live restores and cloning until the provider has restarted with fresh seeding and has been checked. Exclude restored systems where this cannot be done.

SCO PRNGD interoperates but is outside the qualified TLS profile. Boot fallback can restore PRNGD. Its shared pool can be exhausted by SSH and repeated curl starts. The executable cannot distinguish providers. Check before relying on TLS. There is no alternate source inside curl.

A missing or empty service can cause startup failure (exit 2), even for HTTP or file URLs. A silent listener can stall before --max-time or --connect-timeout takes effect. Use an external process deadline for unattended work. A successful probe does not guarantee a reply to the next request.

## Trust store

Use the complete package with its 3 December 2026 Mozilla bundle, or specify an independently maintained trust file with --cacert. The default file is /usr/local/share/curl/cacert.pem. There is no directory fallback. Keep administrator trust files separate. Removing this package removes its copies there and at /usr/local/ssl/cert.pem, which can also affect OpenSSL. Update trust data as authorities change.

An explicitly named nonexistent file can return 2, invalid CA data 77, and an untrusted issuer or wrong hostname 60. Treat all as failures.
