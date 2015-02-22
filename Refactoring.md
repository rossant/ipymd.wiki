## Classes

```
BaseMarkdownReader
    # Can be overriden:

    rules  # regex, with maybe (?P<name>...) available in the callbacks

    parse_block_code(m)
    parse_fences(m)

    parse_block_html(m)

    parse_text(m)

    # Not overriden:
    iter_cells()  # yield {'cell_type': 'markdown' or 'code',
                  #        'source': 'some text',
                  #        'output': 'some text output'}


BaseMarkdownWriter

    append_markdown(source)
    append_code(input, output=None)

    contents

    save(file)


NotebookWriter
    append_markdown(source)
    append_code(input, output=None, image=None)

    contents

    save(file)


NotebookReader
    __init__(self, cells)

    iter_cells()  # yield {'cell_type': 'markdown' or 'code',
                  #        'source': 'some text',
                  #        'output': 'some text output',
                  #        'image': 'b64cbgb05c...'}

```

## Modules

* `markdown.py`: base Markdown readers/writers + default ones
* `notebook.py`: Notebook reader/writer
* `atlas.py`: AtlasMarkdownReader/Writer, HTML parsers
* `scripts.py`: some CLI scripts
* `contents_manager.py`: IPython notebook bindings
* `tests/test_***.py`: unit tests