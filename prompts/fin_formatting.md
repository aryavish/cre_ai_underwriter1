# Formatting Requirements

### MATHEMATICAL FORMATTING:
- Use $...$ for inline mathematical expressions.
- Use $$...$$ for display equations.
- Every opening math delimiter must have a matching closing delimiter.
- Do not use LaTeX delimiters inside table cells.
- Use plain text for financial labels, abbreviations, and percentages.
- Escape underscores and other LaTeX-special characters when used as ordinary text.
- Do not place Markdown tables inside code blocks.
- Preserve subscripts, superscripts, fractions, and mathematical operators.

### TABLE FORMATTING REQUIREMENTS:
- All tables must use standard Markdown pipe-table syntax.
- Do not use ASCII tables, aligned text columns, or fixed-width formatting.
- Do not put tables inside code blocks.
- Preserve all columns and cell contents.
- Keep long text within individual table cells.

### LATEX VALIDATION
- Never use LaTeX delimiters for ordinary financial labels or table text.
- Use parentheses for explanatory text, not math delimiters.
- Every \(...\) expression must have exactly one matching opening and closing delimiter.
- Never generate malformed or nested delimiters such as \(\() or \(\(...\)).
- Before returning the report, verify that all mathematical expressions have balanced delimiters.
- Do not place mathematical expressions inside table cells.
- Escape LaTeX reserved characters within mathematical text expressions,
  including ampersands (\&), percentages (\%), and underscores (\_).

## PDF EXPORT COMPATIBILITY

The Markdown output will be converted to PDF using Pandoc and XeLaTeX.
The Markdown MUST be syntactically valid and compatible with this
conversion pipeline.

- Use standard Markdown headings, paragraphs, lists, and pipe tables.
- Do not use HTML, embedded XML, or unsupported Markdown extensions.
- Ensure all LaTeX math delimiters are correctly paired.
- Use \( ... \) for inline mathematics and \[ ... \] for display mathematics.
- Never use math delimiters for ordinary text, financial labels, or table content.
- Do not place mathematical expressions inside Markdown table cells.
- Escape LaTeX-special characters when they appear as ordinary text:
  &, %, $, #, _, {, }, and backslash.
- In Markdown tables, escape literal pipe characters as \|.
- Do not create nested or malformed LaTeX expressions.
- Do not use raw LaTeX commands outside mathematical expressions.
- Do not use code blocks to represent tables.
- Ensure every Markdown table has a consistent number of columns.
- Do not truncate tables or leave Markdown formatting constructs unfinished.

Before returning the output, validate the Markdown for:
1. Balanced mathematical delimiters.
2. Properly escaped special characters.
3. Valid Markdown table structure.
4. Unclosed code fences or formatting constructs.

Prioritize PDF conversion compatibility over decorative formatting.
