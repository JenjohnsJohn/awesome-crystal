# awesome-crystal

Crystal resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [crystal-lang.org/reference](https://crystal-lang.org/reference/)
- [kemalcr.com](https://kemalcr.com/)
- [luckyframework.org](https://luckyframework.org/)
- [shardbox.org](https://shardbox.org/)

## Practical comparison

Create a typed JSON record and reject a malformed timestamp at the request boundary.

Compare a minimal HTTP handler with a framework controller using the same schema.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
