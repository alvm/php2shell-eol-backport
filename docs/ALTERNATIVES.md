# Alternatives and how this project compares

Vendor status as of 23 November 2026 (CIQ: 23 October) and, for the issues of 17 December 2026, as of
17 December 2026, 19:36 UTC; community projects as of 23 October 2026. If something
here is out of date or wrong, please open an issue.

## Vendors: the stock EL6 / EL7 packages

| Vendor | EL7 `php-5.4.16` | EL6 `php-5.3.3` | Notes |
|---|---|---|---|
| Red Hat | RHEL 7 extended support (ELS) only: `php-5.4.16-48.el7_9.1`, [RHSA-2026:88693](https://access.redhat.com/errata/RHSA-2026:88693) (23 Oct), fixes CVE-2026-109619; `php-5.4.16-48.el7_9.2`, [RHSA-2026:101337](https://access.redhat.com/errata/RHSA-2026:101337) (22 Nov), fixes the issues of 19 Nov 2026 that apply to PHP 5.4 (all except CVE-2026-129289, which Red Hat lists as affected without a fix) | no update | [RHSB-2026-013](https://access.redhat.com/security/vulnerabilities/RHSB-2026-013) (22 Oct): RHEL 7 is "Only affected by CVE-2026-109619 — In a default configuration, the version of PHP in use is vulnerable"; the CVE-2026-109618 code is not present. RHEL 6: affected by both, "Out of support scope". For the issues of 19 Nov 2026 see bulletin [RHSB-2026-020](https://access.redhat.com/security/vulnerabilities/RHSB-2026-020). Issues of 17 Dec 2026: Red Hat's VEX data lists RHEL 7 as affected by CVE-2026-151113, CVE-2026-150630 and CVE-2026-128988, with no fix yet, and RHEL 6 as "Out of support scope"; most of the other issues were not assessed yet |
| Oracle | Oracle Linux 7 Extended Support only: `php-5.4.16-48.0.1.el7`, [ELSA-2026-88693](https://linux.oracle.com/errata/ELSA-2026-88693.html) (29 Oct), "Backport fix for CVE-2026-109619" | no update | the OL7 update is in the `ol7_x86_64_latest_ELS` channel, not on the public yum server (the source RPM is public). Issues of 19 Nov 2026: nothing published yet (23 Nov). Issues of 17 Dec 2026: no CVE pages yet |
| TuxCare ELS (commercial) | php2shell fixed on 21 Oct 2026, `php-5.4.16-48.el7.tuxcare.els21` ([CLSA-2026:1792611997](https://errata.tuxcare.com/els_os/rhel7els/CLSA-2026-1792611997.html)) | php2shell fixed on 21 Oct 2026, `php-5.3.3-50.el6_10.tuxcare.ol.els27` ([CLSA-2026:1792611737](https://errata.tuxcare.com/els_os/oraclelinux6els/CLSA-2026-1792611737.html)) | subscription; builds for CentOS, RHEL and Oracle Linux. For CVE-2026-126714 see their [CVE tracker](https://cve.tuxcare.com/els/cve/CVE-2026-126714). Issues of 17 Dec 2026: their CVE tracker lists php among the affected packages; we did not see a fix yet |
| CIQ Bridge (commercial, CentOS 7) | no fix planned | — | [KB article](https://kb.ciq.com/article/security-advisories/cve-php2shell-mitigation): "No patched PHP package will be available for Bridge" |

The Red Hat and Oracle EL7 updates sort above this project's packages, so `yum update` replaces
`.php2shell.N` with them on a system that gets updates from these extended support channels. Red Hat's
`php-5.4.16-48.el7_9.2` covers the issues of 19 Nov 2026 that apply to PHP 5.4; Oracle's `php-5.4.16-48.0.1.el7`
does not yet. Neither covers the issues of 17 Dec 2026, so updating to them from release 5 brings those back.

If you already have a TuxCare subscription, use their packages: they come with vendor support and cover other
vulnerabilities too. TuxCare describes the same design as this project ("disable the session upload progress
handler and harden request state after bailout", "memory_limit and allocation overflow fatals now print to stderr
and terminate the process"). Their source was not compared.

Outside Enterprise Linux, Ubuntu ships the fix for its PHP 5.5 package on 14.04 LTS
(`php5 5.5.9+dfsg-1ubuntu4.29+esm18`, [USN-8948-2](https://ubuntu.com/security/notices/USN-8948-2)), through the
Ubuntu Pro Legacy Support add-on. Its source is available to subscribers only.

## Free community patches for PHP 5.3 / 5.4

Most community ports target the last upstream releases (5.4.45, 5.3.29), the version used by PHP installers,
control panels and Docker images. The EL6 / EL7 packages are a different source tree: PHP 5.4.16 / 5.3.3 with
many fixes backported by the vendor.

| Project | Target | Provides |
|---|---|---|
| this project | vendor `php-5.4.16-48.el7` (RHEL / CentOS / Oracle Linux / Scientific Linux 7), `php-5.3.3-50.el6_10` (EL6) | patches against the vendor trees, vendor spec files, container build, CI with the PHP test suite |
| [leonlai-tw/php-eol-cve-2026-109618-109619](https://github.com/leonlai-tw/php-eol-cve-2026-109618-109619) | Amazon Linux 2 `php-5.4.16-46.amzn2.0.7` (derived from the RHEL 7 package), Amazon Linux 1 `php-5.3.29`, Remi `php73` on EL7 | patches, build scripts |
| [soopermouse/PHP2SHELL_PHP5.4_patch](https://github.com/soopermouse/PHP2SHELL_PHP5.4_patch) | vendor `php-5.4.16-48.el7` | patches, spec file; marked by its author as a release candidate, not built as RPM |
| [deconstruction/EOLphp-php2shell-patches](https://github.com/deconstruction/EOLphp-php2shell-patches) | vendor `php-5.3.3-50.el6_10`; upstream 5.2.17 … 8.1.34 | source patches |
| [Anton-Barinov/php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches) | upstream 5.4 … 8.1 | source patches (a minimal variant and the author's own variant that keeps session upload progress working), build scripts, CI |
| [vperetti/php-cve-2026-109618-109619-backports](https://github.com/vperetti/php-cve-2026-109618-109619-backports) | upstream 5.4.45 … 7.3.33 | source patches |
| [nft-syou/php-5.4.45-php2shell-patch](https://github.com/nft-syou/php-5.4.45-php2shell-patch) | upstream 5.4.45 | source patch |
| [valentin-marquez/php](https://github.com/valentin-marquez/php) | upstream 5.4.45 … 8.1 | source patches, build script |
| [waksboy/fixed-fpm-cve-2026-109618-and-109619-images](https://github.com/waksboy/fixed-fpm-cve-2026-109618-and-109619-images) | upstream 5.0 … 8.1 | source patches, Docker images |
| [Qsnh/php2shell-fixed](https://github.com/Qsnh/php2shell-fixed) | BT Panel builds of 5.4 … 8.1 | patched source packages, install scripts |
| [linuxeye/lnmp](https://github.com/linuxeye/lnmp) | the LNMP installer's 5.3 … 5.6 builds | source patches |

There are many more for PHP 5.6 and 7.x. Mitigations that do not change PHP itself, such as
[HOSTED-POWER/php_uploadprogress_guard](https://github.com/HOSTED-POWER/php_uploadprogress_guard), are not listed.

## The two PHP 5.4.16 ports compared

This project and leonlai-tw's Amazon Linux 2 port both start from the RHEL 7 `php-5.4.16` code and were made
independently. The table compares them with the official PHP 7.4 backport
([712e60f9ed](https://github.com/php/php-src/commit/712e60f9edfd03f0960fc4fc3c2c375f42b90aa2)); leonlai-tw
state as of commit `cb40b1c`.

| Change in the official fix | this project | leonlai-tw (AL2) |
|---|---|---|
| Allocation failures (`zend_mm_safe_error()` and the four "Possible integer overflow" checks in `zend_alloc.c`) print the error and `_exit(1)` instead of `zend_bailout()` | yes | yes, same code |
| `zend_mm_panic()`: `exit()` → `_exit()` | yes | no |
| `Balloc()` errors in `zend_strtod.c` take the same exit path | yes | no |
| String concatenation size overflow takes the same exit path (upstream: `ZEND_CONCAT` / `ZEND_FAST_CONCAT` handlers; PHP 5.4: `concat_function()`, which also gets the missing size check in its second branch) | yes | no (listed as not ported) |
| Session upload progress disabled | yes | yes, same code |
| SAPI request fields set to `NULL` after `efree()` | yes | yes, same code |
| `zend_llist_destroy()` resets `head` / `tail` | yes | yes, same code |
| `shutdown_executor()` resets `EG(error_handling)` / `EG(exception)` | yes | yes, same code |
| `PG(http_globals)` cleared and `PG(modules_activated)` reset at request shutdown | yes, in `php_request_shutdown()` | yes, in `php_request_shutdown()` and also in `php_request_shutdown_for_hook()`, which no SAPI of the RHEL build calls |
| Multipart parts: keep only `Content-Disposition` / `Content-Type`, ignore duplicates | yes | yes, same code |
| `max_multipart_body_parts` limit | yes | no |
| Hash table, VM and other PHP 7 engine changes | not applicable | not applicable |

The core of the fix is the same line for line in both ports. This project also ports the remaining fatal error
paths and the multipart part limit of the official fix. For comparison, Red Hat's own PHP 7.4 update for RHEL 8
(`php-7.4.33-8`) carries the whole official patch except the `max_multipart_body_parts` part, because that
package already had the limit from an earlier fix (CVE-2023-0662).

Two more ports of the vendor trees appeared on 21 Oct: soopermouse's for `php-5.4.16-48.el7` and the
`php-5.3.3-50.el6_10` patch of deconstruction. soopermouse's port carries the same changes as this project except
the string concatenation size check; deconstruction's patches carry all of them and also reset two more engine
stacks. This compares which changes are present, not a line-by-line review.
