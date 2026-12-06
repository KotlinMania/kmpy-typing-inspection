# kmpy-typing-inspection

Kotlin Multiplatform transliteration scaffold for [typing-inspection `v0.4.5`][upstream].

- **Upstream archive**: `typing_inspection-0.4.5.tar.gz`
- **SHA-256**: `7f16c411e7930dc79596d42ab44672a3fe5f60eb34b781a1647e7872363120c7`
- **License**: `MIT`
- **Kotlin namespace**: `io.github.kotlinmania.typinginspection`
- **Package source root**: `tmp/typing_inspection-0.4.5/src/typing_inspection/` (3 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 3 `.py`, 1 `.pyi`
- **Sibling `kmpy-*` dependencies**: `kmpy-typing-extensions`

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://github.com/pydantic/typing-inspection
