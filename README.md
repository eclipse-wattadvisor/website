# Eclipse WattAdvisor Documentation

This repository contains the published HTML documentation for the Eclipse WattAdvisor project.

The documentation is generated from the source repository
[`eclipse-wattadvisor/wattadvisor`](https://github.com/eclipse-wattadvisor/wattadvisor)
and then copied into this repository.

## Contents

The website includes:

- a project overview and description of the optimization methodology
- installation and usage instructions
- an example of modeling a local energy system
- API documentation for the Python packages
- documentation for the data models and optimization components

The local entry point is [`index.html`](index.html).

## View the Documentation Locally

Serve the files with a local HTTP server:

```bash
python -m http.server 8000
```

The documentation is then available at <http://localhost:8000>.

## Automatic Updates

The GitHub Actions workflow [`.github/workflows/main.yml`](.github/workflows/main.yml)
runs daily and on manual dispatch:

1. The `eclipse-wattadvisor/wattadvisor` repository is checked out.
2. Its generated HTML directory is copied into this repository.
3. The updated files are automatically committed and pushed.

Changes should not be made directly to generated files because they may be overwritten
by the next automated run.

## Contributing

Changes to the documentation source should be submitted to the source repository
[`eclipse-wattadvisor/wattadvisor`](https://github.com/eclipse-wattadvisor/wattadvisor)
instead.

Additional guidance is available in
[`CONTRIBUTING.md`](CONTRIBUTING.md).
Contributing to this project requires an Eclipse Contributor Agreement (ECA).

## License

This project is licensed under the Eclipse Distribution License - v1.0.
See [`LICENSE.md`](LICENSE.md) for details.
