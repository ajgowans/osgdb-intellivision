# Obscure Systems Games DB for MiSTer - Intellivision

**Testing candidate.** Physical gameplay validation is pending.

303 Intellivision cartridges and programs for the [official core](https://github.com/MiSTer-devel/Intv_MiSTer). The baseline is 191 verified MAME entries, including nine ECS cartridges. MAME split chips are packaged as Intellicart ROMs with explicit mapping and CRC16; four raw images use recognized core CRC mappings. Additional preserved legacy games use checked Intellicart headers or raw candidate formats in separate review folders. ECS and Intellivoice system firmware remain outside this games database. Eight MAME unsupported/partial entries and two firmware entries are held. Legacy homebrew and raw-mapping candidates still require hardware tests.

### Installation

```ini
[ajgowans/osgdb-intellivision]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-intellivision/db/db.json.zip
```
