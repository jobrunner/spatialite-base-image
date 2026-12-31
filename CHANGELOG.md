# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.52] - 2026-12-31

### Fixed

- Removed the `pull_request_target` triggers from the Renovate and Refresh Release PRs workflows: GitHub's default Actions policy for public repositories blocks them, so every edit of a Renovate PR produced a failed (`startup_failure`) run. A ticked rebase checkbox in a Renovate PR now takes effect on the next hourly Renovate run; a newly `auto-version`-labelled PR is refreshed on the next push to master or via Actions → Refresh Release PRs → Run workflow.

## [3.0.51] - 2026-12-31

### Changed

- `OSGeo/PROJ` 9.9.0 → 9.9.1

## [3.0.50] - 2026-12-31

### Changed

- `alpine` 3.24 (`f59abe6`) → 3.25 (`deacde4`)

## [3.0.49] - 2026-12-31

### Changed

- `renovatebot/github-action` v46.3.15 (`ebcbb51`) → v48.0.4 (`6207c0d`)

## [3.0.48] - 2026-12-31

### Changed

- `actions/create-github-app-token` v3.3.0 (`64ab729`) → v3.5.0 (`acaece7`)
- `github/codeql-action` v4.39.3 (`33d7b85`) → v4.39.7 (`536ab0c`)
- `renovatebot/github-action` v46.3.13 (`266fef2`) → v46.3.15 (`ebcbb51`)
- `softprops/action-gh-release` v3.0.4 (`8a0cd65`) → v3.1.1 (`4b16ca3`)

## [3.0.47] - 2026-12-31

### Security

- CVE-2026-154739 (HIGH) in `sqlite` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine`, `alpine-dev`)
- CVE-2026-154739 (HIGH) in `sqlite-dev` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine-dev`)
- CVE-2026-154739 (HIGH) in `sqlite-libs` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine`, `alpine-dev`)
- CVE-2026-154740 (HIGH) in `sqlite` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine`, `alpine-dev`)
- CVE-2026-154740 (HIGH) in `sqlite-dev` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine-dev`)
- CVE-2026-154740 (HIGH) in `sqlite-libs` 3.54.1-r1, fixed in 3.54.1-r2 (`alpine`, `alpine-dev`)

## [3.0.46] - 2026-12-29

### Security

- CVE-2026-158231 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.4, fixed in 0.11.1-6ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-158231 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.4, fixed in 0.11.1-6ubuntu4.5 (`ubuntu-dev`)

## [3.0.45] - 2026-12-24

### Security

- CVE-2026-146837 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146837 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-146837 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146837 (MEDIUM) in `libc6` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146837 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-146838 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146838 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-146838 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146838 (MEDIUM) in `libc6` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-146838 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-148716 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148716 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-148716 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148716 (MEDIUM) in `libc6` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148716 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.8, fixed in 2.43-2ubuntu2.9 (`ubuntu-dev`)

## [3.0.44] - 2026-12-22

### Security

- CVE-2026-131918 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-131918 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-137717 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-138338 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144713 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144714 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-144716 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.3, fixed in 1.22.1-2ubuntu4.4 (`ubuntu-dev`)

## [3.0.43] - 2026-12-20

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.42] - 2026-12-20

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.41] - 2026-12-20

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.40] - 2026-12-19

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.39] - 2026-12-19

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.38] - 2026-12-19

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.37] - 2026-12-18

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111480 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111481 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111482 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111878 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111950 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111951 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111952 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-111954 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124333 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124334 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl3t64-gnutls` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4-gnutls-dev` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-125700 (MEDIUM) in `libcurl4t64` 8.18.0-1ubuntu2.8, fixed in 8.18.0-1ubuntu2.9 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139841 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139842 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139843 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-139845 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151128 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-151129 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.7 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.36] - 2026-12-18

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.35] - 2026-12-18

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-60876 (LOW) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2025-60876 (LOW) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-124747 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-38755 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r35 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.34] - 2026-12-17

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `login.defs` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-150246 (HIGH) in `passwd` 1:4.17.4-2ubuntu3.1, fixed in 1:4.17.4-2ubuntu3.2 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.33] - 2026-12-17

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38753 (MEDIUM) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r34 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `busybox-binsh` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-38754 (HIGH) in `ssl_client` 1.37.0-r32, fixed in 1.37.0-r33 (`alpine`, `alpine-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.32] - 2026-12-17

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-82522 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.3, fixed in 0.11.1-6ubuntu4.4 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.31] - 2026-12-16

### Security

- CVE-2021-31879 (MEDIUM) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2025-15649 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-119586 (HIGH) in `sqlite` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-dev` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine-dev`)
- CVE-2026-119586 (HIGH) in `sqlite-libs` 3.54.1-r0, fixed in 3.54.1-r1 (`alpine`, `alpine-dev`)
- CVE-2026-148636 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-148636 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-16599 (LOW) in `wget` 1.25.0-2ubuntu4.4, fixed in 1.25.0-2ubuntu4.5 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-40558 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.5, fixed in 5.40.1-7ubuntu0.6 (`ubuntu-dev`)
- CVE-2026-91094 (MEDIUM) in `dpkg` 1.23.7ubuntu1, fixed in 1.23.7ubuntu1.1 (`ubuntu`, `ubuntu-dev`)

## [3.0.30] - 2026-12-15

### Security

- CVE-2026-140038 (MEDIUM) in `binutils` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `binutils-common` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `libbinutils` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `libctf0` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-140038 (MEDIUM) in `libsframe3` 2.46-3ubuntu2.1, fixed in 2.46-3ubuntu2.2 (`ubuntu-dev`)
- CVE-2026-35370 (MEDIUM) in `rust-coreutils` 0.10.0-1ubuntu2~26.04.1, fixed in 0.10.0-1ubuntu2~26.04.2 (`ubuntu`, `ubuntu-dev`)

## [3.0.29] - 2026-12-14

### Security

- CVE-2026-17591 (MEDIUM) in `libarchive-dev` 3.8.5-1ubuntu2.3, fixed in 3.8.5-1ubuntu2.4 (`ubuntu-dev`)
- CVE-2026-17591 (MEDIUM) in `libarchive13t64` 3.8.5-1ubuntu2.3, fixed in 3.8.5-1ubuntu2.4 (`ubuntu-dev`)

## [3.0.28] - 2026-12-12

### Security

- CVE-2026-102010 (MEDIUM) in `gcc-16-base` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libasan8` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libatomic1` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libcc1-0` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libgcc-s1` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libgfortran5` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libgomp1` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libhwasan0` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libitm1` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `liblsan0` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libquadmath0` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libstdc++6` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libtsan2` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)
- CVE-2026-102010 (MEDIUM) in `libubsan1` 16-20260322-1ubuntu1, fixed in 16-20260322-1ubuntu1.1 (`ubuntu-dev`)

## [3.0.27] - 2026-12-10

### Security

- CVE-2026-100290 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-100290 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-100290 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-100290 (MEDIUM) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-100290 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-107784 (MEDIUM) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-107784 (MEDIUM) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-107784 (MEDIUM) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-107784 (MEDIUM) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115559 (LOW) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115559 (LOW) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115559 (LOW) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115559 (LOW) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115791 (HIGH) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115791 (HIGH) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115791 (HIGH) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115791 (HIGH) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-115819 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-115819 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-115819 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-115819 (MEDIUM) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-115819 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-116566 (MEDIUM) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-116566 (MEDIUM) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-116566 (MEDIUM) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-116566 (MEDIUM) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-119170 (MEDIUM) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-119170 (MEDIUM) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-119170 (MEDIUM) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-119170 (MEDIUM) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-121758 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-121758 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-121758 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-121758 (MEDIUM) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-121758 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-124024 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-124024 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-124024 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-124024 (MEDIUM) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-124024 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-124249 (MEDIUM) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-124249 (MEDIUM) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-124249 (MEDIUM) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-124249 (MEDIUM) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-126765 (MEDIUM) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-126765 (MEDIUM) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-126765 (MEDIUM) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-126765 (MEDIUM) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-126765 (MEDIUM) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-136270 (HIGH) in `libc-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-136270 (HIGH) in `libc-dev-bin` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-136270 (HIGH) in `libc-gconv-modules-extra` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-136270 (HIGH) in `libc6` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-136270 (HIGH) in `libc6-dev` 2.43-2ubuntu2.7, fixed in 2.43-2ubuntu2.8 (`ubuntu-dev`)
- CVE-2026-142494 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142494 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142494 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142495 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142495 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142495 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142496 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142496 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142496 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142499 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142499 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142499 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142501 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142501 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142501 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142502 (MEDIUM) in `libheif-dev` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142502 (MEDIUM) in `libheif-plugin-aomdec` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-142502 (MEDIUM) in `libheif1` 1.21.2-3ubuntu0.7, fixed in 1.21.2-3ubuntu0.8 (`ubuntu-dev`)
- CVE-2026-16052 (MEDIUM) in `pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-16052 (MEDIUM) in `python3` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-16052 (MEDIUM) in `python3-pyc` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)
- CVE-2026-16052 (MEDIUM) in `python3-pycache-pyc0` 3.14.10-r2, fixed in 3.14.11-r0 (`alpine-dev`)

## [3.0.26] - 2026-12-08

### Changed

- `go` 1.27.4 → 1.27.5

## [3.0.25] - 2026-12-08

### Security

- CVE-2026-107080 (MEDIUM) in `libopenjp2-7` 2.5.4-1ubuntu0.1, fixed in 2.5.4-1ubuntu0.2 (`ubuntu-dev`)
- CVE-2026-107080 (MEDIUM) in `libopenjp2-7-dev` 2.5.4-1ubuntu0.1, fixed in 2.5.4-1ubuntu0.2 (`ubuntu-dev`)
- CVE-2026-114949 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114949 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114950 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114950 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114951 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114951 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114952 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114952 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114953 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-114953 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116303 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116303 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116304 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116304 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116306 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116306 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116307 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116307 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116308 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116308 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116309 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116309 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116310 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116310 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116311 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116311 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116312 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116312 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116313 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116313 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116314 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116314 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116315 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116315 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116316 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116316 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116317 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116317 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116318 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116318 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116319 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116319 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116320 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116320 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116321 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116321 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116322 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116322 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116323 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116323 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116325 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116325 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116326 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116326 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116327 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116327 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116328 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116328 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116329 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116329 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116330 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116330 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116331 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116331 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116332 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116332 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116333 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116333 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116335 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116335 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116336 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-116336 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120139 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120139 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120141 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120141 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120142 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120142 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120143 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120143 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120144 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120144 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120145 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120145 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120146 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120146 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120147 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120147 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120148 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120148 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120149 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120149 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120150 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120150 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120151 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120151 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120152 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120152 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120153 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120153 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120154 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-120154 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-124851 (MEDIUM) in `libzstd-dev` 1.5.7+dfsg-3, fixed in 1.5.7+dfsg-3ubuntu0.1 (`ubuntu-dev`)
- CVE-2026-124851 (MEDIUM) in `libzstd1` 1.5.7+dfsg-3, fixed in 1.5.7+dfsg-3ubuntu0.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-127428 (MEDIUM) in `libmysqlclient-dev` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-127428 (MEDIUM) in `libmysqlclient24` 8.4.13-0ubuntu0.26.04.2, fixed in 8.4.13.1-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-135901 (MEDIUM) in `login.defs` 1:4.17.4-2ubuntu3, fixed in 1:4.17.4-2ubuntu3.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-135901 (MEDIUM) in `passwd` 1:4.17.4-2ubuntu3, fixed in 1:4.17.4-2ubuntu3.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-141595 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.4, fixed in 2.7.4-1ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-141595 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.4, fixed in 2.7.4-1ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-141596 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.4, fixed in 2.7.4-1ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-141596 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.4, fixed in 2.7.4-1ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-14661 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-14661 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-16237 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-16237 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-16240 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-16240 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-18447 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-18447 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-6460 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-6460 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-6467 (MEDIUM) in `libpq-dev` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)
- CVE-2026-6467 (MEDIUM) in `libpq5` 18.6-0ubuntu0.26.04.1, fixed in 18.7-0ubuntu0.26.04.1 (`ubuntu-dev`)

## [3.0.24] - 2026-12-04

### Security

- CVE-2026-48959 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48959 (MEDIUM) in `perl` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48959 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-48959 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48961 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48961 (MEDIUM) in `perl` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48961 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-48961 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48962 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48962 (MEDIUM) in `perl` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-48962 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-48962 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-7017 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-7017 (MEDIUM) in `perl` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-7017 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-7017 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-9538 (MEDIUM) in `libperl5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-9538 (MEDIUM) in `perl` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-9538 (MEDIUM) in `perl-base` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-9538 (MEDIUM) in `perl-modules-5.40` 5.40.1-7ubuntu0.4, fixed in 5.40.1-7ubuntu0.5 (`ubuntu-dev`)

## [3.0.23] - 2026-12-03

### Changed

- `ubuntu` 26.04 (`d66b366`) → 26.04 (`a8417de`)

## [3.0.22] - 2026-12-03

### Security

- CVE-2026-129975 (MEDIUM) in `libgpgme-dev` 2.0.1-2build1, fixed in 2.0.1-2ubuntu0.1 (`ubuntu-dev`)
- CVE-2026-129975 (MEDIUM) in `libgpgme45` 2.0.1-2build1, fixed in 2.0.1-2ubuntu0.1 (`ubuntu-dev`)
- CVE-2026-52584 (MEDIUM) in `libjxl-dev` 0.11.1-6ubuntu4.2, fixed in 0.11.1-6ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-52584 (MEDIUM) in `libjxl0.11` 0.11.1-6ubuntu4.2, fixed in 0.11.1-6ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `bsdutils` 1:2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `libblkid1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `libmount1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `libsmartcols1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `libuuid1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `login` 1:4.16.0-2+really2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `mount` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `util-linux` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-76642 (MEDIUM) in `uuid-dev` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `bsdutils` 1:2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `libblkid1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `libmount1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `libsmartcols1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `libuuid1` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `login` 1:4.16.0-2+really2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `mount` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `util-linux` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-78408 (MEDIUM) in `uuid-dev` 2.41.3-3ubuntu2.2, fixed in 2.41.3-3ubuntu2.4 (`ubuntu-dev`)

## [3.0.21] - 2026-12-02

### Security

- CVE-2026-107161 (MEDIUM) in `libsasl2-2` 2.1.28+dfsg1-9ubuntu3, fixed in 2.1.28+dfsg1-9ubuntu3.1 (`ubuntu-dev`)
- CVE-2026-107161 (MEDIUM) in `libsasl2-modules-db` 2.1.28+dfsg1-9ubuntu3, fixed in 2.1.28+dfsg1-9ubuntu3.1 (`ubuntu-dev`)
- CVE-2026-107493 (LOW) in `libcrypto3` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine`, `alpine-dev`)
- CVE-2026-107493 (LOW) in `libssl3` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine`, `alpine-dev`)
- CVE-2026-107493 (LOW) in `openssl-dev` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine-dev`)
- CVE-2026-107494 (HIGH) in `libcrypto3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-107494 (HIGH) in `libssl3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-107494 (HIGH) in `openssl-dev` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine-dev`)
- CVE-2026-119371 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119371 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119371 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119372 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119372 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119372 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119373 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119373 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119373 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119374 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119374 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119374 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119375 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119375 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119375 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119376 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119376 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119376 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119377 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119377 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119377 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119378 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119378 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119378 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119379 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119379 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119379 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119591 (MEDIUM) in `libsqlite3-0` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-119591 (MEDIUM) in `libsqlite3-dev` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu-dev`)
- CVE-2026-119591 (MEDIUM) in `sqlite3` 3.46.1-9ubuntu0.4, fixed in 3.46.1-9ubuntu0.5 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-121482 (MEDIUM) in `libcrypto3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-121482 (MEDIUM) in `libssl3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-121482 (MEDIUM) in `openssl-dev` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine-dev`)
- CVE-2026-124709 (HIGH) in `libcrypto3` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine`, `alpine-dev`)
- CVE-2026-124709 (HIGH) in `libssl3` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine`, `alpine-dev`)
- CVE-2026-124709 (HIGH) in `openssl-dev` 3.5.9-r1, fixed in 3.5.9-r2 (`alpine-dev`)
- CVE-2026-137992 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.3, fixed in 2.7.4-1ubuntu0.4 (`ubuntu-dev`)
- CVE-2026-137992 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.3, fixed in 2.7.4-1ubuntu0.4 (`ubuntu-dev`)
- CVE-2026-63379 (MEDIUM) in `libevent-2.1-7t64` 2.1.12-stable-10ubuntu0.2, fixed in 2.1.12-stable-10ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-84785 (LOW) in `libcrypto3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-84785 (LOW) in `libssl3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-84785 (LOW) in `openssl-dev` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine-dev`)
- CVE-2026-84786 (MEDIUM) in `libcrypto3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-84786 (MEDIUM) in `libssl3` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine`, `alpine-dev`)
- CVE-2026-84786 (MEDIUM) in `openssl-dev` 3.5.9-r1, fixed in 3.5.10-r0 (`alpine-dev`)

## [3.0.20] - 2026-11-27

### Security

- CVE-2026-0989 (LOW) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine`, `alpine-dev`)
- CVE-2026-0989 (LOW) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-0989 (LOW) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-0990 (MEDIUM) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-0990 (MEDIUM) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-0990 (MEDIUM) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-0992 (LOW) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-0992 (LOW) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-0992 (LOW) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-102633 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-102633 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107364 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107708 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107778 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-107884 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-111423 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112314 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112315 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112316 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112317 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112318 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112319 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112320 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112321 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112322 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-112323 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-113351 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-113351 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-115506 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-115506 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-117610 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-117610 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-118370 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-118370 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-118380 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-119079 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-11979 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine`, `alpine-dev`)
- CVE-2026-11979 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-11979 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-124317 (MEDIUM) in `libexpat` 2.10.0-r0, fixed in 2.11.0-r0 (`alpine-dev`)
- CVE-2026-124317 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-124317 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-128241 (MEDIUM) in `libexpat` 2.10.0-r0, fixed in 2.11.0-r0 (`alpine-dev`)
- CVE-2026-128241 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-128241 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-12912 (MEDIUM) in `libtiff-dev` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu-dev`)
- CVE-2026-12912 (MEDIUM) in `libtiff6` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-12912 (MEDIUM) in `libtiffxx6` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu-dev`)
- CVE-2026-134703 (MEDIUM) in `libexpat` 2.10.0-r0, fixed in 2.11.0-r0 (`alpine-dev`)
- CVE-2026-134703 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-134703 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-15003 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-1757 (MEDIUM) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine`, `alpine-dev`)
- CVE-2026-1757 (MEDIUM) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-1757 (MEDIUM) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r5 (`alpine-dev`)
- CVE-2026-19548 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-19548 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3441 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-3442 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4647 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-4775 (MEDIUM) in `libtiff-dev` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu-dev`)
- CVE-2026-4775 (MEDIUM) in `libtiff6` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu`, `ubuntu-dev`)
- CVE-2026-4775 (MEDIUM) in `libtiffxx6` 4.7.0-3ubuntu5, fixed in 4.7.0-3ubuntu5.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-6846 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71199 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `krb5-multidev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libgssapi-krb5-2` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libgssrpc4t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libk5crypto3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkadm5clnt-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkadm5srv-mit12` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkdb5-10t64` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkrb5-3` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkrb5-dev` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-71200 (MEDIUM) in `libkrb5support0` 1.22.1-2ubuntu4.1, fixed in 1.22.1-2ubuntu4.3 (`ubuntu-dev`)
- CVE-2026-77214 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-77214 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-86137 (MEDIUM) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86137 (MEDIUM) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86137 (MEDIUM) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86138 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86138 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86138 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86139 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86139 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86139 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86140 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86140 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86140 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86141 (LOW) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86141 (LOW) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86141 (LOW) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86142 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86142 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86142 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86143 (HIGH) in `libxml2` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine`, `alpine-dev`)
- CVE-2026-86143 (HIGH) in `libxml2-dev` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-86143 (HIGH) in `libxml2-utils` 2.13.9-r3, fixed in 2.13.9-r4 (`alpine-dev`)
- CVE-2026-90803 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90803 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-90828 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91781 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `binutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `binutils-common` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `binutils-x86-64-linux-gnu` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `libbinutils` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `libctf-nobfd0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `libctf0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `libgprofng0` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-91782 (MEDIUM) in `libsframe3` 2.46-3ubuntu2, fixed in 2.46-3ubuntu2.1 (`ubuntu-dev`)
- CVE-2026-93990 (MEDIUM) in `libexpat1` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)
- CVE-2026-93990 (MEDIUM) in `libexpat1-dev` 2.7.4-1ubuntu0.2, fixed in 2.7.4-1ubuntu0.3 (`ubuntu-dev`)

## [3.0.19] - 2026-11-20

### Security

- CVE-2026-86144 (HIGH) in `libxml2` 2.13.9-r2, fixed in 2.13.9-r3 (`alpine`, `alpine-dev`)
- CVE-2026-86144 (HIGH) in `libxml2-dev` 2.13.9-r2, fixed in 2.13.9-r3 (`alpine-dev`)
- CVE-2026-86144 (HIGH) in `libxml2-utils` 2.13.9-r2, fixed in 2.13.9-r3 (`alpine-dev`)

## [3.0.18] - 2026-11-20

### Security

- CVE-2026-99082 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99083 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99085 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99086 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99087 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99100 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99103 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99105 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99106 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99109 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99110 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99111 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99112 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99113 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99114 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99115 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99116 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99117 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99118 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99120 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99121 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99122 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99123 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99124 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99125 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99126 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99127 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99128 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99129 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99130 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99131 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99132 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99133 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99134 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99135 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99136 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99137 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99138 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99139 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99140 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99141 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99142 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99143 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99146 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99147 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99148 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99149 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99150 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99151 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99152 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99153 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99154 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99155 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99156 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99157 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99158 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99159 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99160 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99161 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99162 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99163 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99164 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99165 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99166 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99167 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99168 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99169 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99171 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99172 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99173 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99174 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99175 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99176 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99178 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99179 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99180 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99181 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99182 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99183 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99184 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99185 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99186 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99187 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99188 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99189 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99190 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99191 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99192 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99201 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99202 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99203 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99204 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99205 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99206 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99208 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99209 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99210 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99211 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99212 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99213 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99214 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99215 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99216 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99218 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99219 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99220 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99221 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99222 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99223 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99224 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99225 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99226 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99227 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99228 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99229 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99230 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99231 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99232 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99233 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99234 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99235 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99236 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99237 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99238 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99244 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99245 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99246 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99247 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99249 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99250 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99251 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99254 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99255 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99256 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99257 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99258 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99261 (MEDIUM) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99284 (HIGH) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)
- CVE-2026-99285 (LOW) in `linux-libc-dev` 7.0.0-43.43, fixed in 7.0.0-44.44 (`ubuntu-dev`)

## [3.0.17] - 2026-11-19

### Security

- CVE-2026-107496 (MEDIUM) in `libcrypto3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-107496 (MEDIUM) in `libssl3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-107496 (MEDIUM) in `openssl-dev` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine-dev`)
- CVE-2026-88822 (MEDIUM) in `libcrypto3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-88822 (MEDIUM) in `libssl3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-88822 (MEDIUM) in `openssl-dev` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine-dev`)
- CVE-2026-88823 (MEDIUM) in `libcrypto3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-88823 (MEDIUM) in `libssl3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-88823 (MEDIUM) in `openssl-dev` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine-dev`)
- CVE-2026-95691 (MEDIUM) in `libcrypto3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-95691 (MEDIUM) in `libssl3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-95691 (MEDIUM) in `openssl-dev` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine-dev`)
- CVE-2026-95692 (MEDIUM) in `libcrypto3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-95692 (MEDIUM) in `libssl3` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine`, `alpine-dev`)
- CVE-2026-95692 (MEDIUM) in `openssl-dev` 3.5.9-r0, fixed in 3.5.9-r1 (`alpine-dev`)

## [3.0.16] - 2026-11-16

### Changed

- `ubuntu` 26.04 (`065aa86`) → 26.04 (`d66b366`)

## [3.0.15] - 2026-11-13

### Security

- glibc 2.43-2ubuntu2.4 → 2.43-2ubuntu2.7 (`libc6`, `libc-bin`,
  `libc-gconv-modules-extra`; `ubuntu`, `ubuntu-dev`): CVE-2026-18374,
  CVE-2026-84243, CVE-2026-8674, CVE-2026-86805, CVE-2026-95818,
  CVE-2026-97399 (MEDIUM). The rebuild pulls the fixed packages.

### Fixed

- The scheduled security scan downloads a fresh Trivy DB on every run. It
  used to restore the DB cached by the first run of the day, so CVEs
  published later that day went unnoticed until the next day and no
  security release PR was opened.

## [3.0.14] - 2026-11-12

### Changed

- `ubuntu` 26.04 (`6a06111`) → 26.04 (`065aa86`)

## [3.0.13] - 2026-11-10

### Changed

- Renovate also runs after every push to master, so open Renovate PRs are
  rebased (and re-numbered) right after a release instead of up to an hour
  later
- Ticking a checkbox in the Dependency Dashboard or a Renovate PR (e.g.
  rebase/retry) starts Renovate right away. Only human edits trigger a run;
  Renovate's own dashboard updates do not

### Fixed

- `refresh-release-prs.yml` and the new Renovate PR trigger use
  `pull_request_target`, so they also run for PRs with merge conflicts
  (GitHub skips `pull_request` workflows for those). Both run master's
  workflow and never execute code from the PR
- Their concurrency groups moved onto the job: skipped runs (bot edits,
  other labels) no longer replace a pending run that was really requested

## [3.0.12] - 2026-11-10

### Changed

- `docker/build-push-action` v7.3.0 (`53b7df9`) → v7.4.0 (`c3c9e26`)
- `docker/login-action` v4.6.0 (`dbcb813`) → v4.8.0 (`8aa5831`)
- `docker/setup-buildx-action` v4.3.0 (`37fe631`) → v4.4.1 (`f87e599`)
- `github/codeql-action` v4.37.9 (`cdf488f`) → v4.39.3 (`33d7b85`)
- `softprops/action-gh-release` v3.0.3 (`efb3536`) → v3.0.4 (`8a0cd65`)

## [3.0.11] - 2026-11-10

### Fixed

- `refresh-release-pr.sh` requires a clean working tree and stops if the
  merge of master never started, instead of committing a re-numbered release
  without master
- `refresh-release-pr.sh` auto-resolves README.md conflicts only in the
  image tag examples; other version conflicts (e.g. the go-sqlite3
  dependency) are left to a human instead of silently taking master's side

## [3.0.10] - 2026-11-10

### Changed

- `OSGeo/PROJ` 9.8.1 → 9.9.0

## [3.0.9] - 2026-11-10

### Added

- `refresh-release-prs.yml`: after every push to master, open PRs labelled
  `auto-version` get master merged in and their release re-numbered (same
  level and release notes), pushed as the GitHub App so CI runs. A Renovate
  auto-merge no longer leaves manual PRs with a taken VERSION and CHANGELOG
  conflicts
- `refresh-release-pr.sh` does the same locally; conflicts outside VERSION,
  CHANGELOG.md and README version examples abort the merge for a human
- `bump-release.sh` accepts `-` as section for entries that bring their own
  `### Section` headings

### Changed

- The PROJ source tarball is downloaded from the GitHub release
  (`OSGeo/PROJ`) instead of download.osgeo.org, which was unreachable and
  broke every build. Same file, same SHA256; the Renovate post-upgrade task
  computes checksums from the same URL

## [3.0.8] - 2026-11-10

### Changed

- The `-dev` images now gate on fixable MEDIUM and LOW findings too, like
  the runtime images (merge build, PR build, security scan). Every fixable
  vulnerability in any image triggers a security release
- `bump-release.sh` takes `--level patch|minor|major`, so manual PRs can
  bump VERSION, CHANGELOG and the README examples in one step. It now
  keeps README edits made on the branch and refuses to run instead of
  silently discarding hand edits to CHANGELOG.md

### Removed

- The monthly in-place rebuild (`rebuild.yml`). It refreshed `X.Y.Z` tags
  with a new digest and no changelog entry; Renovate (base image digests,
  Go patches) and the 6-hourly security scan now ship every fix as its own
  patch release

### Fixed

- The manual release workflow (`release.yml`) refuses versions whose tag
  already exists, so a published version can no longer be rebuilt in place

## [3.0.7] - 2026-11-10

### Changed

- `go` 1.27.3 → 1.27.4

## [3.0.6] - 2026-11-10

### Changed

- `go` 1.26.10 → 1.27.3

## [3.0.5] - 2026-11-10

### Changed

- Dependency updates move from Dependabot to self-hosted Renovate
  (`.github/workflows/renovate.yml`, hourly, authenticated as a GitHub App).
  Every Renovate PR is a complete patch release: a post-upgrade task bumps
  `VERSION`, adds a CHANGELOG entry and updates the README tag examples
  (`.github/scripts/`). Rebuilt base images (digest updates) and Go patch
  releases auto-merge once CI is green; everything else is reviewed
- Base images are pinned by digest (`alpine:3.24@sha256:...`,
  `ubuntu:26.04@sha256:...`), so a patched upstream image now triggers a
  release instead of waiting for the monthly rebuild
- Renovate also tracks `PROJ_VERSION` and `GO_VERSION` (previously manual)
  and recomputes their download checksums
- The security scan of the published images runs every 6 hours instead of
  weekly. Fixable findings above the release gate (runtime: LOW and up,
  `-dev`: HIGH and up) open a security release PR (CVE list in the
  CHANGELOG) that auto-merges once the rebuilt images pass the Trivy gate.
  The PR is rebuilt against the default branch on every scan, so a release
  merged in the meantime never leaves it stale

### Security

- The Go toolchain tarball in the dev images is now verified against its
  official SHA-256 checksum (`GO_SHA256_AMD64` / `GO_SHA256_ARM64`)

## [3.0.4] - 2026-11-02

### Changed

- The runtime images now also fail the vulnerability gates (merge build,
  PR build, weekly scan) on fixable LOW findings, so every vulnerability
  with an available fix blocks a runtime release. The `-dev` images keep
  gating on HIGH/CRITICAL

## [3.0.3] - 2026-10-31

### Changed

- The vulnerability gates (merge build, PR build, weekly scan) now fail the
  runtime images on fixable MEDIUM findings as well, not only HIGH/CRITICAL.
  The `-dev` images keep gating on HIGH/CRITICAL: they are build stages only,
  and a stricter dev gate would hold back runtime patches because nothing is
  promoted unless every image passes

### Fixed

- Package upgrades were served from the build cache: the `apk upgrade` /
  `apt-get upgrade` layers only re-ran when the distro base image digest
  changed, so merge builds and the monthly rebuild republished stale
  packages. The first 3.0.3 build reused python 3.14.8 in `alpine-dev` and
  failed its own CRITICAL gate (CVE-2026-115557). A per-run
  `PACKAGE_REFRESH` build arg now busts only those layers; the PROJ /
  SpatiaLite builder stage stays cached

- Weekly security scan gate scanned with a frozen vulnerability DB: the
  gating Trivy step restored the previous run's DB cache over the fresh DB
  the SARIF step had just downloaded, then skipped the DB update. It
  reported 0 findings for the go1.26.8 toolchain in the dev images while
  the SARIF step flagged its stdlib CVEs. The gate now reuses the fresh DB
  (`cache: false`). Image contents are unchanged from 3.0.2

## [3.0.2] - 2026-10-26

### Security

- Go upgraded from 1.26.8 to 1.26.10 in dev images (fixes 13 stdlib
  vulnerabilities in `net/http`, `net/textproto`, `crypto/tls`,
  `crypto/x509`, `os` and `html/template`, among them CVE-2026-78667,
  CVE-2026-78669 and CVE-2026-97031). The Trivy gate rejected the
  2026-10-26 rebuild on these, which also held back the runtime images
- Runtime images pick up libtiff 4.7.2-r0 (Alpine) via the build-time
  package upgrade (fixes CVE-2026-4775)

## [3.0.1] - 2026-09-06

### Changed

- CI builds each architecture natively (implements #15): the build stage of
  `build-images.yml` now runs per-arch on native runners (`ubuntu-latest` /
  `ubuntu-24.04-arm`), pushes per-arch candidates (`<flavor>-ci-<arch>`) and
  merges them into the multi-arch candidate manifest with
  `docker buildx imagetools create`. QEMU is no longer used anywhere - the
  v3.0.0 release build spent >2h emulating the arm64 PROJ/libspatialite
  compile; native builds take minutes
- Buildx cache scopes are now per flavor AND architecture

## [3.0.0] - 2026-09-05

### BREAKING CHANGES

- **Runtime images: PROJ is now built without network support** (implements
  #13): PROJ CDN grid downloads (`PROJ_NETWORK`) are no longer available in
  the `alpine` and `ubuntu` runtime images. In return, `libcurl`, `c-ares`
  and `nghttp2` - recurring CVE sources - are gone from the runtime images
  entirely. The `-dev` images keep the distro PROJ with network support.

### Changed

- PROJ 9.8.1 and libspatialite 5.1.0 are compiled from checksum-verified
  sources in a multi-stage builder (`ENABLE_CURL=OFF`); GEOS, librttopo,
  SQLite, libxml2, minizip and libtiff remain distro packages
- Image sizes: alpine 88 → 85 MB, ubuntu 310 → 277 MB
- Note: the self-built `libproj`/`libspatialite` are invisible to package
  scanners (no apk/dpkg entry). Their versions are pinned as build ARGs
  (`PROJ_VERSION`, `SPATIALITE_VERSION`) in the runtime Dockerfiles and must
  be bumped manually when new upstream releases ship

## [2.0.0] - 2026-09-05

### BREAKING CHANGES

- **Runtime images no longer ship GDAL** (implements #6): the `alpine` and
  `ubuntu` runtime images now contain only the SpatiaLite stack (SQLite,
  SpatiaLite, GEOS, PROJ, librttopo). On Alpine this also removes the heavy
  Python dependency chain (`python3`, `py3-gdal`, `py3-numpy`, expat, libpng,
  giflib, ...), which was the main source of recurring CVE findings in
  downstream scans. If you need `gdalinfo`/`ogr2ogr` at runtime, use the
  `-dev` images or install GDAL yourself.
- The `-dev` images are unchanged and keep the full GDAL toolchain
  (plus headers, gcc, pkg-config, Go).

### Added

- Monthly rebuild workflow (`.github/workflows/rebuild.yml`): republishes the
  current release tags on the 1st of each month with fresh base image
  packages (same X.Y.Z, new digest), so published images pick up security
  patches between releases. Runs the full build → test → scan → promote
  pipeline; failing rebuilds are never promoted.

### Changed

- Runtime image tests no longer expect GDAL; GDAL checks moved to the dev
  image test suite
- Per-flavor OCI image descriptions (runtime images are no longer described
  as containing GDAL)

## [1.6.2] - 2026-09-05

### Changed

- Updated all GitHub Actions to their latest releases (Dependabot):
  `checkout` v5 → v7.0.1, `build-push-action` v6 → v7.3.0,
  `login-action` v3 → v4.6.0, `setup-qemu-action`/`setup-buildx-action`
  v3 → v4.3.0, `codeql-action/upload-sarif` v3 → v4.37.9,
  `action-gh-release` v2 → v3.0.3, `hadolint-action` v3.3.0 → v3.5.0
- Images rebuilt with the latest base image package updates

## [1.6.1] - 2026-09-05

### Added

- Lint job in CI: hadolint for all Dockerfiles plus Trivy misconfiguration
  scan (mirrors the local pre-commit hooks)

### Changed

- CI/CD pipeline hardening:
  - Merge builds now follow build → test → scan → promote: images are pushed
    under a CI candidate tag (`<flavor>-ci`), tested and scanned, and only
    then promoted to their final tags (including `latest`) via
    `docker buildx imagetools create` - broken images can no longer reach
    `latest`
  - Images are now tested on native arm64 runners (`ubuntu-24.04-arm`) in
    addition to amd64; previously arm64 images were never tested
  - Manual releases (`release.yml`) now run the same build → test → scan →
    promote pipeline as CI instead of pushing untested images; shared logic
    lives in the reusable workflow `build-images.yml`
  - Concurrency groups serialize merge builds and manual releases so they
    cannot race each other on image tags
  - All GitHub Actions are pinned to commit SHAs (supply-chain hardening,
    kept up to date by Dependabot); `build-push-action` upgraded to v6,
    `action-gh-release` to v2, `checkout` to v5
  - Workflows declare least-privilege `permissions` at the top level
  - Buildx cache uses a separate scope per image flavor
  - PR validation runs for pull requests against any target branch
    (stacked PRs included)
- `USER` directive now uses numeric `10001:10001` instead of the username so
  Kubernetes `runAsNonRoot` verification works (fixes hadolint DL3066)

## [1.6.0] - 2026-09-05

### Security

- Fixed all known fixable HIGH/CRITICAL CVEs in all images:
  - Alpine base image upgraded from 3.21 to 3.24 (fixes CVE-2026-31789 in
    OpenSSL, CVE-2025-54874 in openjpeg, plus HIGH severity CVEs in zlib,
    musl, libpng, libexpat, libxml2, nghttp2 and Python)
  - `apk upgrade` (Alpine) and `apt-get upgrade` (Ubuntu) now run during
    image builds so security patches released after the base image are
    always applied (fixes CVE-2026-45447 in OpenSSL on Ubuntu)
  - Go upgraded from 1.24.4 (EOL) to 1.26.8 in dev images (fixes
    CVE-2025-68121 and ~20 HIGH severity stdlib CVEs)

### Added

- Weekly security scanning (`.github/workflows/security-scan.yml`):
  - Trivy scans all published images every Monday 06:00 UTC (and on demand)
  - Results are uploaded as SARIF to GitHub Code Scanning
  - Workflow fails when fixable HIGH/CRITICAL vulnerabilities are found
- Trivy vulnerability gate in PR builds: pull requests fail when the built
  image contains fixable HIGH/CRITICAL vulnerabilities
- Dependabot configuration (`.github/dependabot.yml`): weekly updates for
  Docker base images and GitHub Actions

## [1.5.0] - 2025-12-19

### Added

- Go 1.24.4 to dev images (alpine-dev, ubuntu-dev)
  - Multi-arch support (amd64/arm64) with automatic architecture detection
  - PATH and GOPATH environment variables configured
  - Enables Go development with CGO bindings
- Claude Code hooks for development workflow protection:
  - PreToolUse hook prevents direct commits to main/master branches
  - Enforces VERSION and CHANGELOG.md updates before PR creation

## [1.4.0] - 2025-12-18

### Added

- Security hardening for all images:
  - Non-root user `spatialite` (UID 10001) runs by default
  - SUID/SGID bits removed from all binaries
- Security documentation in README.md and CLAUDE.md

### Changed

- Dev images now also run as non-root by default (override with `--user root`)

## [1.3.1] - 2025-12-17

### Added

- OCI image labels for GitHub Container Registry (description, version, source, license)
- Claude Code hook to auto-update README examples when VERSION changes

## [1.3.0] - 2025-12-17

### Changed

- Improved CI/CD workflow with stricter validation:
  - VERSION must be valid SemVer format
  - VERSION must not exist as git tag
  - CHANGELOG must have entry for VERSION
- PRs now build and test without pushing to registry
- Releases happen automatically on merge to main
- Separated manual release workflow for emergency use

## [1.2.0] - 2025-12-17

### Changed

- Upgraded Alpine base image from 3.20 to 3.21
- Upgraded Ubuntu base image from 24.04 to 26.04

## [1.1.0] - 2025-12-17

### Changed

- Migrated CI/CD from GitLab CI to GitHub Actions
- Changed container registry from GitLab Registry to GitHub Container Registry (ghcr.io)
- Repository moved to `github.com/jobrunner/spatialite-base-image`
- Images now available at `ghcr.io/jobrunner/spatialite-base-image`

## [1.0.0] - 2025-12-15

### Added

- Initial release of multi-architecture Docker images (amd64/arm64)
- **Runtime images** (minimal, for production):
  - `alpine-1.0.0` - Alpine 3.20 based
  - `ubuntu-1.0.0` - Ubuntu 24.04 based
- **Development images** (with headers, compilers, pkg-config for CGO):
  - `alpine-dev-1.0.0` - Alpine 3.20 based
  - `ubuntu-dev-1.0.0` - Ubuntu 24.04 based
- Pre-configured environment variables:
  - `SPATIALITE_SECURITY=relaxed`
  - `SQLITE_ENABLE_LOAD_EXTENSION=1`
  - `LD_LIBRARY_PATH=/usr/lib:/usr/local/lib`
- Semantic versioning with `X.Y.Z`, `X.Y`, `X` tags
- Comprehensive test suite for runtime and dev images
- GitLab CI/CD pipeline for automated multi-arch builds

### Included Libraries

- GDAL 3.9.3 (Alpine) / 3.8.4 (Ubuntu)
- SQLite 3.45.x
- SpatiaLite 5.1.0
- GEOS 3.12.x
- PROJ 9.4.x
- librttopo 1.1.0

[1.5.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.5.0
[1.4.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.4.0
[1.3.1]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.3.1
[1.3.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.3.0
[1.2.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.2.0
[1.1.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.1.0
[1.0.0]: https://github.com/jobrunner/spatialite-base-image/releases/tag/v1.0.0
