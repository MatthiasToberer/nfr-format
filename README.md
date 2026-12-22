# NFR – Negative Film Roll format

An open file format for the record of one roll of analog film: camera, lens, film stock,
every frame with its exposure settings, metering, location and a reference picture, and how
the roll was developed.

NFR is written by light-meter and film-logging apps and read by anything that works with
negatives afterwards: scanning and negative-inversion tools, archives, photo libraries.
Anyone may read and write it without asking or paying.

| | |
|---|---|
| Extension | `.nfr` |
| Container | ZIP with `roll.json` at the root and optional `frames/NN.jpg` and `negatives/NN.jpg` |
| Media type | `application/vnd.nfr+zip` |
| Apple UTI | `com.negativicer.nfr` |
| Version | 1.2 (draft) |

## Contents

- [`SPEC.md`](SPEC.md) – the specification
- [`schema.json`](schema.json) – JSON Schema (draft 2020-12) for `roll.json`
- [`example/roll.json`](example/roll.json) – a complete example roll

## Implementations

| Software | Role |
|---|---|
| [Negativicer](https://negativicer.com) (iOS) | writes |
| [NegPy](https://github.com/MatthiasToberer/NegPy) | reads |
| [lightcraft](https://github.com/MatthiasToberer/lightcraft/tree/negativicer-roll-data) | reads |
| [DumbConvert](https://github.com/MatthiasToberer/dumbconvert/tree/nfr-import) | reads (test, branch `nfr-import`): pairs scans with frames, prints frames as metered |

Using NFR in your app? Open an issue or pull request to be listed here.

## Validate a file

```sh
unzip -p roll.nfr roll.json > roll.json
npx ajv-cli validate --spec=draft2020 -s schema.json -d roll.json
```

## Feedback

Proposals and questions: GitHub issues, [r/Negativicer](https://www.reddit.com/r/Negativicer/)
or support@negativicer.com.

## License

The specification text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/);
the JSON Schema and examples are [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
Implementing NFR needs no permission. See [LICENSE](LICENSE).
