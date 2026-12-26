# json5-blood: a port of the Python library json5 in Blood

json5-blood is an independent port of part of the Python library [json5](https://github.com/dpranke/pyjson5) 0.17.3 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: reading JSON5, which is JSON with comments, names without quotes and trailing commas. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`loads` and `load`, with `encoding`, `strict` and `allow_duplicate_keys`

**Limits:** No `dumps`, no hooks and no `start` or `consume_trailing`. Escapes for surrogates, such as `\ud83d`, and more than 500 levels are refused. Error messages have no position. The original reads text with a general grammar engine, while the port reads each byte once and leaves the last step to Python's `json`, which is written in C.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/json5-blood.git
cd json5-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("json5")
```

## Tests

3 tests in Blood, and 6041 cases with the same result as the original. The port refused 17 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read a settings file of 331 characters | 5.51 | 0.014 | 394 times faster |
| Read 4,616 characters of plain JSON | 55.4 | 0.0777 | 713 times faster |
| Read `{a: 1}` | 0.256 | 0.00541 | 47 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can json5-blood replace the Python library json5?

Only for the part it covers: `loads` and `load`, with `encoding`, `strict` and `allow_duplicate_keys`. No `dumps`, no hooks and no `start` or `consume_trailing`. Escapes for surrogates, such as `\ud83d`, and more than 500 levels are refused. Error messages have no position. The original reads text with a general grammar engine, while the port reads each byte once and leaves the last step to Python's `json`, which is written in C. For input it does not cover it stops with an error. You build it yourself, and importing json5 still loads the original.

### Is json5-blood faster than json5?

In the main task (Read a settings file of 331 characters) this project measured 5.51 ms for the original and 0.014 ms for the Blood version, which is 394 times faster. No measured task was slower.

### Does json5-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
