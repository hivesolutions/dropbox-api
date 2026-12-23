# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python release candidate removed from the continuous integration pipeline
* Latest version of the checkout action in the CI workflows
* Python 3.13, 3.14 and 3.15 in the continuous integration pipeline
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

*

## [0.2.6] - 2024-09-24

### Added

* Support for file-like objects in the `upload_large_file()` method

## [0.2.5] - 2024-09-09

### Changed

* Major code restructuring to make it compliant with `black`

### Fixed

* Issue related to old way of passing `oauth_token` to the client

## [0.2.4] - 2023-06-13

### Fixed

* Small issue with the refresh token operation

## [0.2.3] - 2023-06-13

### Added

* Support for interactive OAuth login

## [0.2.2] - 2023-06-01

### Added

* Support for the `list_shared_links` method

## [0.2.1] - 2023-06-01

### Added

* Support for the `metadata_file` endpoint

## [0.2.0] - 2023-05-31

### Added

* Support for the file download endpoint
