# PHP security releases of 17 December 2026: review for PHP 5.4 and 5.3

On 17 December 2026 PHP released 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1 with 15 security advisories: 5 critical,
3 high and 7 medium. PHP publishes no fixes for 8.1 and older. This page lists all 15 for the PHP 5.4.16 package of
RHEL / Oracle Linux 7 and the PHP 5.3.3 package of RHEL / Oracle Linux 6: which apply, which release 5 fixes and why
the others do not apply.

In short: 9 of the 15 apply to the PHP 5 code of at least one of the two packages, and release 5 fixes all 9. Release 5
also fixes a crash that release 4 brought into the SOAP extension (GH-25628, see below).

## How we checked

* For each advisory we read the upstream fix on the PHP-8.2 branch and the code it changes, then the same code in the
  vendor source trees (EL7 `php-5.4.16-48.el7`, EL6 `php-5.3.3-50.el6_10`, each with releases 1 to 4 applied).
* We checked which parts the vendor packages build: EL7 builds mod_php (not thread-safe), php-cli with php-cgi, php-fpm,
  php-mysqlnd and php-soap, and no Firebird driver. EL6 builds mod_php and a thread-safe mod_php (`php-zts`, for the
  worker MPM), php-cli with php-cgi, php-fpm and php-soap; its MySQL extensions use libmysqlclient, not mysqlnd, and it
  has no Firebird driver either.
* The ports follow the upstream fixes. Where PHP 5 needs a different approach, the patch and the table below say so.
* The ports were then built and tested on EL6 and EL7, with release 4 as the comparison; the checks and their
  results are in the README, [How it was verified](../README.md#how-it-was-verified).

## Results

| CVE | Advisory | Severity | Issue | EL7 5.4.16 | EL6 5.3.3 | Result |
|---|---|---|---|---|---|---|
| CVE-2026-151113 | [GHSA-6mvj-rw88-vq2q](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) | critical | mod_php use-after-free on internal redirects | affected | affected | **fixed in release 5** |
| CVE-2026-150630 | [GHSA-q3c8-9r63-7m6r](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) | critical | mod_php memory corruption after an aborted `virtual()` / SSI include | affected | affected | **fixed in release 5** |
| CVE-2026-128988 | [GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) | critical | shell escaping bypass with legacy multibyte charsets | affected | affected | **fixed in release 5** |
| CVE-2026-151070 | [GHSA-2pc2-jj6q-5rph](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph) | critical | mysqlnd escaping with the `gb18030` charset | not affected | not affected | not applicable |
| CVE-2026-150691 | [GHSA-72xx-jh52-448m](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m) | critical | OPcache JIT memory corruption | not affected | not affected | not applicable |
| CVE-2024-8928 | [GHSA-626f-5vcj-8h2p](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p) | high | uploaded files left on disk when the request startup fails | affected (php-cgi, php-fpm) | affected (php-cgi, php-fpm) | **fixed in release 5** |
| CVE-2026-150185 | [GHSA-m3cg-vcm6-v2vc](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc) | high | stale multibyte state hangs shell escaping on thread-safe builds | not built (no ZTS) | affected (`php-zts`) | **fixed in release 5** |
| CVE-2026-150739 | [GHSA-2cjx-4p9f-p5vq](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq) | high | unbounded loop in `DateTimeZone::getTransitions()` | not affected | not affected | not applicable |
| CVE-2026-151083 | [GHSA-588p-2r25-9crr](https://github.com/php/php-src/security/advisories/GHSA-588p-2r25-9crr) | medium | mysqlnd over-reads from a malicious server | affected (php-mysqlnd) | not built (no mysqlnd) | **fixed in release 5** (EL7) |
| CVE-2026-151055 | [GHSA-m3cq-rxj5-32q9](https://github.com/php/php-src/security/advisories/GHSA-m3cq-rxj5-32q9) | medium | SOAP schema attribute that refers to itself | affected | affected | **fixed in release 5** |
| CVE-2026-151056 | [GHSA-2j6r-mvv5-p6pf](https://github.com/php/php-src/security/advisories/GHSA-2j6r-mvv5-p6pf) | medium | SOAP schema group references without a depth limit | affected | affected | **fixed in release 5** |
| CVE-2026-150387 | [GHSA-q8fm-p8fx-h6r6](https://github.com/php/php-src/security/advisories/GHSA-q8fm-p8fx-h6r6) | medium | XSS in the sample PHP-FPM `status.html` | affected | affected | **fixed in release 5** |
| CVE-2026-151112 | [GHSA-jh9v-8282-q3w8](https://github.com/php/php-src/security/advisories/GHSA-jh9v-8282-q3w8) | medium | PDO Firebird returns uninitialized memory | not built | not built | not applicable |
| CVE-2026-150690 | [GHSA-846w-7xwm-8x7c](https://github.com/php/php-src/security/advisories/GHSA-846w-7xwm-8x7c) | medium | OPcache shared cache type confusion | not affected | not affected | not applicable |
| CVE-2026-150728 | [GHSA-8mvj-9vcm-2r68](https://github.com/php/php-src/security/advisories/GHSA-8mvj-9vcm-2r68) | medium | session files handler path existence leak in strict mode | not affected | not affected | not applicable |

## Fixed

| CVE | Upstream commit | Patch | What the port does |
|---|---|---|---|
| CVE-2026-151113 | [0c69d112068](https://github.com/php/php-src/commit/0c69d11206801343dab346d883829a9971ed8aee) | Patch9018 | mod_php never starts a PHP request inside the active one. A redirect to PHP while a PHP request runs (an `ErrorDocument` after a failed body read or a rejected response header, for example) is deferred until the active request has shut down; an Apache error found while PHP reads the body is handed back to Apache after the shutdown; output after the response has ended is discarded. A script included with `virtual()` or SSI still runs inside the active request and no longer clears its bailout target. |
| CVE-2026-150630 | [281b94760ae](https://github.com/php/php-src/commit/281b94760aea8cb68a7f4b0da70f71d554aa1817) | Patch9019 | After a bailout in a script included with `virtual()` or SSI, the including script does not resume: the request bails out once Apache has returned to PHP. **PHP 5 difference:** see the next section. |
| CVE-2026-128988, CVE-2026-150185 | [ad97abde763](https://github.com/php/php-src/commit/ad97abde76357439b6a841bd10a822ae6f9b2bd7) | Patch9017 | `escapeshellcmd()` (and the fifth argument of `mail()`, which uses it) and `escapeshellarg()` escape a multibyte character byte by byte when it contains an ASCII byte other than a digit, put an empty quoted string between a byte with the high bit set and the escaping backslash or a following digit, and reset the multibyte state for each string and after an invalid sequence. The Windows part of the upstream fix is not ported (not built on EL). |
| CVE-2024-8928 | [45d7350a8ad](https://github.com/php/php-src/commit/45d7350a8ad72b92787a9910281ceab2b7ed6afc) | Patch9016, Patch9020 | When `php_request_startup()` fails, the uploaded files are removed; php-cgi and php-fpm then exit without the normal request shutdown (Patch9016). Release 1 of this project ends the process with `_exit()` when a request exceeds `memory_limit`, which is the PHP 5 counterpart of the hard memory limit of PHP 8: like upstream, a hook removes the uploaded files of the request right before that exit, in every SAPI (Patch9020). PHP 5 has no request body stream, so that part of the upstream fix does not apply; in the thread-safe EL6 build only the files of the thread that exceeds the limit are removed, upstream also removes those of the other threads. |
| CVE-2026-151055 | [f5c2909bb4e](https://github.com/php/php-src/commit/f5c2909bb4e0afbfe102e427f20520afcd82c90a) | Patch9013 | SOAP schema fix-up refuses an attribute reference that leads back to an attribute being fixed up ("recursive attribute 'ref'"). |
| CVE-2026-151056 | [5e9f4aded30](https://github.com/php/php-src/commit/5e9f4aded30a5b2451c5cc04eb1414c1a57d6d4e), [4c8dc6d6414](https://github.com/php/php-src/commit/4c8dc6d641486ce484d355d64b2d9de385cb20ba) | Patch9014 | SOAP schema fix-up refuses recursive group and attributeGroup references and limits both the fix-up recursion and the depth of content models, resolved groups included, to 2048 ("nesting level too deep"). |
| CVE-2026-151083 | [b7fee457cb1](https://github.com/php/php-src/commit/b7fee457cb1d1faa5eaf301f0ba3120ac010ebdb) | Patch9015 (EL7) | mysqlnd checks that the second part of the scramble is inside the greeting packet, and its string copy checks the length before it reads a byte. |
| CVE-2026-150387 | [9038f7cf744](https://github.com/php/php-src/commit/9038f7cf744c9579fa2fcb9eb6873f4829f89be7) | Patch9011 | The sample status page of PHP-FPM inserts the values of the status as text, not as HTML. A copy of `status.html` in a document root is not replaced by the package update. |
| GH-25628 | [7d0baa8ae03](https://github.com/php/php-src/commit/7d0baa8ae035620eee1b1f6187b3668cbfa3ac62) | Patch9012 | See "The SOAP crash of release 4". |

## The SOAP crash of release 4 (GH-25628)

Release 4 ported the upstream fix for CVE-2026-129506 (13a0f8c8c16), which keeps the DTD node of a WSDL or schema
document. Upstream found on 2026-11-19 that the kept DTD node can be taken for an element: it carries the name of the
DOCTYPE, so the lookups of `definitions`, `schema` or `Envelope` could return it, and PHP 8.3.37 crashed when a WSDL
imported the W3C XMLDSIG schema, which starts with `<!DOCTYPE schema ...>` (GH-25628). The PHP 5 code of release 4 has
the same lookups: with the upstream test files of GH-25628, `new SoapClient()` crashes on the release 4 packages of EL7
and EL6 and works on release 3 and release 5. Release 5 ports the upstream fix (Patch9012).

## PHP 5 difference: includes that bail out (CVE-2026-150630)

PHP 8 lets the including script continue when the included script ended without leaving its frames behind, for
example after `exit` or an uncaught exception. In PHP 5, `exit` and an uncaught exception are bailouts as well, and
after a bailout PHP 5 does not restore the executor state of the included script (`zend_execute_scripts()` leaves
`EG(active_op_array)` and `EG(return_value_ptr_ptr)`; a compile error leaves the compiler state). Release 5 therefore
stops the request after any bailout in a script that runs through `virtual()` or an SSI include: `exit`, an uncaught
exception, a fatal error or a compile error in the included script also ends the including page, as it would with a
plain `include`.

## Not applicable

* **CVE-2026-151070**: the `gb18030` charset of mysqlnd came with PHP 5.6.0; PHP 5.4 and 5.3 mysqlnd do not know it.
* **CVE-2026-150691, CVE-2026-150690**: OPcache is bundled since PHP 5.5 and the JIT since 8.0.
* **CVE-2026-150739**: PHP 5 returns the stored transitions only; the yearly computation came with PHP 8.1.
* **CVE-2026-150728**: `session.use_strict_mode` came with PHP 5.5.2.
* **CVE-2026-151112**: the vendor packages do not build the Firebird / Interbase drivers.
* **CVE-2026-150185 on EL7** and **CVE-2026-151083 on EL6**: the EL7 package has no thread-safe build, and the EL6
  package has no mysqlnd. The code is fixed in both trees anyway.
* **CVE-2026-151083, column definitions**: the second part of the upstream fix corrects a check added in PHP 7.3; PHP 5.4
  parses column definitions differently and is not changed by this release.

## Limits

* The advisories describe PHP 8 code. Where the PHP 5 code differs, the port follows what the fix protects, not every
  line of it. The differences are listed on this page; the two larger ones also have a comment in the code
  (`SOAP_MAX_XML_DEPTH` in `php_schema.c`, the include bailout in `sapi_apache2.c`). In addition, the PHP 5
  `destroy_uploaded_files_hash()` now resets its pointer, as PHP 8 does, so that the removal at a failed startup
  cannot free the table twice.
* Earlier PHP advisories of 2026 (May to September) are not part of this project; see the README.
