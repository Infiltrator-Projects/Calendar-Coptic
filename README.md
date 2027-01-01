# Coptic Calendar

The Coptic calendar preserves the Egyptian pattern with a fixed four-year intercalation. Its Era of the Martyrs begins with the Diocletian era at Julian 29 August 284. Tout starts the year. The additional short month is a period in its own right.

The InfiltratorOS calendar resource `coptic` implements the rules in the [Coptic Calendar manual](docs/GUIDE.pdf). The PDF includes the historical convention, calculations, numerical limits, worked examples, vocabulary, public interface, reconstruction procedure and tests.

- [History, cultural use and regional variants](docs/HISTORY.md) · also in the [manual](docs/GUIDE.pdf#page=14) from page 14
- [Source history](SOURCE.md)

## Build and verify

Use a native GNU/Linux C++20 toolchain with Make, Bash and binutils. The public declarations are included. No Common source checkout or third-party development library is required for a normal build or test.

```sh
make -j2
make check
make audit-authorities
make sanitise
```

The portable resource is `build/Coptic Calendar.so`. Use `make deb` in a clean Git checkout for the portable Debian package or `make native-deb` for profile-guided compilation. The existing release workflow retains its source and Common revision identities.

## Model boundary

Calendar conversion supplies the civil date. Liturgical observance and Easter tables are separate calculations. The relative offset to Gregorian September changes at Gregorian century exceptions.

## Installed files

The portable and native packages install `/System/Libraries/Calendars/Coptic.so` and `/System/Resources/Manuals/Calendars/Coptic.pdf`. The package identifier remains `calendar-coptic`.
