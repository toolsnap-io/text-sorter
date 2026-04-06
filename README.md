# Text Sorter & Deduplicator 📝

Sort and deduplicate text lines instantly. Clean up lists, remove duplicates, and organize your text data in seconds.

## ✨ Features

- **Sort alphabetically** — A-Z or Z-A ordering
- **Sort by length** — Shortest to longest or vice versa
- **Sort numerically** — Smart numeric sorting
- **Remove duplicates** — One-click deduplication
- **Case handling** — Case-sensitive or case-insensitive sort
- **Reverse order** — Flip any sorted result
- **Random shuffle** — Randomize line order
- **Trim whitespace** — Clean up leading/trailing spaces
- **Remove empty lines** — Strip blank lines automatically
- **Download result** — Save sorted text as a file

## 🚀 Try It Online

👉 **[Use Text Sorter on ToolSnap](https://risetop.top/text-sorter.html)**

## 📖 Usage

1. Visit [risetop.top/text-sorter.html](https://risetop.top/text-sorter.html)
2. Paste your text (one item per line)
3. Choose your sort method and options
4. Get instant results — copy or download

### Example

**Input:**
```
Charlie
alice
Bob
alice
Delta
bob
```

**Output (A-Z, deduplicated, case-insensitive):**
```
alice
Bob
Charlie
Delta
```

## 🔧 Use Cases

- **Clean up lists** — Remove duplicates from name lists, URLs, emails
- **Sort log entries** — Organize server logs or data dumps
- **Prepare data** — Sort inputs for data processing pipelines
- **Deduplicate emails** — Clean email lists for marketing
- ** alphabetize** — Sort vocabulary lists, directories, indexes
- **Randomize** — Shuffle quiz answers, pick random winners

## 📋 Sort Options

| Option | Description |
|--------|-------------|
| A → Z | Alphabetical ascending |
| Z → A | Alphabetical descending |
| Short → Long | By line length ascending |
| Long → Short | By line length descending |
| Numeric | Parse numbers and sort numerically |
| Random | Shuffle lines randomly |
| Reverse | Reverse current order |

## 🛠 Technical Details

- Locale-aware string comparison via `Intl.Collator`
- O(n log n) sorting with deduplication via Set
- Handles Unicode characters correctly
- Processes 100,000+ lines in under 1 second

## 📄 License

MIT License — feel free to use in your projects.

---

**[ToolSnap](https://risetop.top)** — Free online tools for developers.
