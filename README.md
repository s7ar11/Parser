# Link Finder (Micro parser)

A one-file script that scans a range of pages of a site and reports every page where a link to a target domain appears.

## How it works

- `base_url` and `search_link` are set at the top of `Micro_parser.py`
- The script iterates pages 1–2000, parses `<a>` tags and appends matches to `matching_links.txt`
- Each match is written as `page_url>>found_link`, so you can see where the link lives

## Usage

1. Open `Micro_parser.py` and set `base_url` (URL template with `{}`) and `search_link`
2. Run it:

```bash
python Micro_parser.py
```

3. Results are appended to `matching_links.txt`

## Notes

- Early one-off script: parameters are hardcoded and edited by hand
- 5-second delay between pages to stay polite to the target site
- Built to track where a given domain is mentioned across a paginated site
