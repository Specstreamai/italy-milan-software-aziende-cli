# Italy Milan Software Companies CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `it-aziende-lists` catalog, covering **166 verified records** in the full dataset.

* **Full downloadable CSV dataset (166 rows, $15 to $99 instant export):** [https://specstream.ai/data/it-aziende-lists/software-development-companies-a-milano](https://specstream.ai/data/it-aziende-lists/software-development-companies-a-milano)
* **Browse all it aziende lists datasets:** [https://specstream.ai/data/it-aziende-lists](https://specstream.ai/data/it-aziende-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search tech --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Italy Milan Software Companies CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Nome azienda` | Structured field from the live SpecStream it aziende lists dataset |
| `Categoria` | Structured field from the live SpecStream it aziende lists dataset |
| `Città` | Structured field from the live SpecStream it aziende lists dataset |
| `Regione` | Structured field from the live SpecStream it aziende lists dataset |
| `Sito web` | Structured field from the live SpecStream it aziende lists dataset |
| `Stato` | Structured field from the live SpecStream it aziende lists dataset |
| `Affidabilità` | Structured field from the live SpecStream it aziende lists dataset |
| `Source` | Structured field from the live SpecStream it aziende lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/it-aziende-lists)
