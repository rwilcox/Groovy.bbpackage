# Groovy.bbpackage

A [BBEdit](https://www.barebones.com/products/bbedit/) package for the [Groovy](https://groovy-lang.org/) programming language.

## Requirements

- macOS 12 (Monterey) or later
- BBEdit 15 or later
- Python 3 (included with macOS) — for the text filter

## Features

- **Syntax coloring** — All Groovy 4.x keywords (including `trait`, `var`, `sealed`, `record`, `permits`, `yields`) and common GDK built-in names
- **Function navigation** — Classes, interfaces, traits, enums, and methods appear in the function popup
- **Text completion** — Keywords and predefined symbols offered in code context
- **Un/Comment** — Line (`//`) and block (`/* */`) comment toggling via Text > Un/Comment Selection
- **File extensions** — `.groovy`, `.gradle`, `.gvy`, `.gy`, `.gsh`
- **Text filter** — "Only Groovy Stacktrace" strips Java/JDK internals from stack traces

## Installation

```
cd ~/Library/Application\ Support/BBEdit/
mkdir -p Packages
cd Packages
git clone https://github.com/rwilcox/Groovy.bbpackage.git
```

Restart BBEdit.

## Contributing

Please feel free to contribute.

## License

Public domain, unless otherwise stated in the source file.

THE SOFTWARE IS PROVIDED 'AS IS', WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
