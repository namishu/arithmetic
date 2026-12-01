<h1 align="center">Namishu Arithmetic</h1>

<p align="center">Printable arithmetic worksheets for integers, fractions, and decimals.</p>

<p align="center">
  <a href="https://namishu.com"><img src="https://img.shields.io/badge/Namishu-Printables-000000?style=flat" alt="Namishu Printables"></a>
  <a href="https://github.com/namishu/arithmetic/releases/latest"><img src="https://img.shields.io/github/v/release/namishu/arithmetic?label=Version&amp;color=E05D44&amp;style=flat" alt="Latest release"></a>
  <a href="examples/addition.pdf"><img src="https://img.shields.io/badge/PDF-A4_portrait-E05D44?style=flat" alt="PDF: A4 portrait"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&amp;logo=python&amp;logoColor=white" alt="Python 3.10+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22A06B?style=flat" alt="License: MIT"></a>
</p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="#quick-start">Quick start</a> · <a href="docs/levels.md">Level catalog</a> ·
  <a href="#other-commands">Commands</a> · <a href="docs/agent-guide.md">Agent guide</a>
</p>

---

Namishu Arithmetic creates printable arithmetic worksheets for parents preparing daily practice,
teachers assigning classwork, and learners practicing specific operations. Choose an exercise type
and page count to get an A4 PDF ready to print, saving the time spent writing questions and arranging
them on a page. Run it again whenever you need a fresh set of questions.

With **68 levels across 3 series**, the project covers addition, subtraction, multiplication, and division
with integers, fractions, and decimals, including negative numbers, parentheses, mixed operations,
and missing-number exercises. Choose a preset for your practice goal, adjust the layout and number of
problems per page, or fix the random seed to generate the same set of questions again.

<p align="center">
  Sample PDFs: <a href="examples/addition.pdf">Addition</a> · <a href="examples/multiplication.pdf">Multiplication</a> ·
  <a href="examples/fractions.pdf">Fractions</a> · <a href="examples/decimals.pdf">Decimals</a>
</p>

## Installation

Requirements: **Python 3.10+**. Install with either uv or pip.

### With uv

Use [uv](https://docs.astral.sh/uv/getting-started/installation/) to install into an isolated tool environment:

```bash
uv tool install namishu-arithmetic
```

Upgrade with `uv tool upgrade namishu-arithmetic`.
If uv reports that its executable directory is missing from PATH, run `uv tool update-shell` and reopen your terminal.

### With pip

Install into your current Python environment:

```bash
python -m pip install namishu-arithmetic
```

Upgrade with `python -m pip install --upgrade namishu-arithmetic`.

Both methods provide the `arithmetic` command. Check the version with `arithmetic --version`;
PDFs are saved to the output path you specify.

## Quick start

Choose a series and level to generate a worksheet:

| Series (`--series`) | Levels (`--level`) | Content |
|---|---|---|
| `addsub` | 1–24 | Integer addition, subtraction, negative numbers, missing numbers |
| `muldiv` | 1–26 | Integer multiplication/division, parentheses, mixed operations, missing numbers |
| `fraction` | 1–18 | Fractions, decimals, and mixed numeric types |

Each level identifies an exercise preset, described in the [level catalog](docs/levels.md).
For example, `addsub` level 1 adds two integers from 0 to 10; sums may reach 20.

### Generate a PDF

Generate **five pages of addition practice**, saved to `worksheets/addition.pdf`:

```bash
arithmetic generate --series addsub --level 1 --pages 5 --output worksheets/addition.pdf
```

`generate` creates a PDF. The four arguments above specify:

| Argument | Meaning | Required? |
|---|---|---|
| `--series addsub` | Select the addition/subtraction series | Required |
| `--level 1` | Select level 1 within that series | Required |
| `--pages 5` | Generate five pages | Optional; default: 10 pages |
| `--output worksheets/addition.pdf` | Set the PDF file location | Optional; default: `worksheets/{series}/level-{level}.pdf` |

The command prints the file location when complete. Open the PDF and print at actual size on A4 paper.

You can also add these options:

| Option | Purpose |
|---|---|
| `--seed 42` | Reproduce problem content with the same program and dependency versions; omitted seeds are randomly chosen and printed |
| `--disallow-zero-denominator` | Exclude expressions with a zero denominator or divisor; allowed by default |
| `--config worksheet.yaml` | Load layout and problems-per-page settings from a YAML file |
| `--force` | Replace an existing file; existing files cause an error by default |
| `--json` | Return file locations, page counts, exercises, seeds, and other generation details as JSON for programs or agents |

For example, generate **two pages of division practice with no division by zero and a fixed seed**:

```bash
arithmetic generate --series muldiv --level 5 --pages 2 --seed 42 --disallow-zero-denominator --output worksheets/division.pdf
```

For agents or occasional runs, use `uvx` to prepare the execution environment and run the command:

```bash
uvx --from namishu-arithmetic==1.0.0 arithmetic generate --series muldiv --level 1 --pages 5 --output worksheets/multiplication.pdf --json
```

`--from` selects the PyPI package and version; `arithmetic` is its command name.
You can also give an agent the project link and describe what you need:

> Use this project to generate five pages of basic multiplication practice without negative operands,
> saved in worksheets/. Verify the PDF and provide a file link and the generation settings.

## Other commands

### List exercises: `list`

Show every series, level, and exercise name. Use `--series` to filter by series, or `--json` for JSON output.

```bash
arithmetic list
arithmetic list --series muldiv
```

### Inspect a level: `describe`

Show operand ranges, operation rules, examples, and problems per page for one level.
Both `--series` and `--level` are required; `--json` returns JSON output.

```bash
arithmetic describe --series muldiv --level 5
```

### Generate a complete collection: `generate --all`

Create a separate PDF for each of the 68 levels. This command generates one page per level:

```bash
arithmetic generate --all --pages 1 --output-dir worksheets/collection
```

`--all` selects every exercise; `--output-dir` sets the root directory, defaulting to `worksheets`.
Files are stored as `{series}/level-{level}.pdf`.
Batch generation accepts `--pages`, `--seed`, `--disallow-zero-denominator`, `--config`, `--force`, and `--json`.
It cannot be combined with `--series`, `--level`, or `--output`. `--output-dir` is only available with `--all`.

### Help and version

```bash
arithmetic --help
arithmetic generate --help
arithmetic --version
```

`list` and `describe` also accept `--help`.

## Default configuration

| Setting | Default |
|---|---|
| Pages | 10 per PDF |
| Problems per page | Integer series: 10; fraction series: 14, with 12 fixed for levels 8, 9, 17, and 18 |
| Paper | A4 |
| Output path | `worksheets/{series}/level-{level}.pdf` |
| Zero denominators/divisors | Allowed |
| Output language | English |

Series and level must be selected explicitly. Each blank always requires a unique valid rational solution.
Save an override as `worksheet.yaml` to adjust problems per page, margins (in millimeters), and line spacing.
Only supplied settings change; other settings keep their defaults.

```yaml
problems_per_page:
  default: 12
layout:
  margin:
    left_mm: 20
    right_mm: 20
  typography:
    line_spacing_ratio: 1.0
```

```bash
arithmetic generate --series addsub --level 1 --config worksheet.yaml
```

`default` sets the integer series capacity; use `fraction` alongside it to set the fraction series capacity.
The four levels with a fixed 12-question capacity retain that value.
You can also download the [example configuration](examples/override.yaml) and pass its local path to `--config`.

## License

Code and original documentation use the [MIT License](LICENSE).
Generated worksheets may be printed, shared, modified, and sold. Third-party assets follow their own license terms.
