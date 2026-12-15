# Home Assistant Pollenprognos

Custom Home Assistant integration to get pollen levels for locations in Sweden.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

This integration monitors pollen for locations in **Sweden** only. Data is provided by the Palynological Laboratory, Swedish Museum of Natural History.

## Installation

### Install with HACS (recommended)

Add the URL of the repository as a custom integration.

## Usage

### Configure

This integration can be configured via the Home Assistant frontend.

- Go to **Configuration** -> **Integrations**.
- Click on the `+` in the bottom right corner to add a new integration.
- Search for and select the **Pollenprognos** integration from the list.
- Follow the instructions on screen to add the sensors.

### Lovelace

- [pollenprognos-card](https://github.com/krissen/pollenprognos-card) works with the current version (>=v1.1.0) of the integration, as well as earlier versions.
- [lovelace-pollenprognos-card](https://github.com/isabellaalstrom/lovelace-pollenprognos-card) works with versions prior to v1.1.0 of the integration.

## License

Apache-2.0. See [LICENSE](LICENSE).
