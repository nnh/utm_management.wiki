# MarkdownファイルをPDFに変換するスクリプト(Python)

このスクリプト`tools/convert_md_to_pdf.py`は、指定したディレクトリ内のすべてのMarkdown (.md) ファイルをPDFに変換します。出力ディレクトリが指定されていない場合、入力ディレクトリ内にPDFファイルが保存されます。

## 必要なライブラリ

このスクリプトを実行するには、以下のPythonライブラリが必要です。

- `markdown`: MarkdownをHTMLに変換するためのライブラリ
- `weasyprint`: HTMLをPDFに変換するライブラリ
- `json`: 設定ファイルの読み込みに使用

インストールするには、以下のコマンドを使用してください:

```bash
pip install markdown weasyprint
```

## 設定ファイル (config.json)
設定ファイル (config.json) には、入力ディレクトリと出力ディレクトリのパスを指定する必要があります。このファイルの例は以下のようになります。

config.jsonの例
```
{
  "input_directory": "Documents/markdown_files",
  "output_directory": "Documents/pdf_output"
}
```
- input_directory: 変換したいMarkdownファイルが格納されているディレクトリ（相対パス）
- output_directory: 変換後のPDFファイルを保存するディレクトリ（相対パス）。指定しない場合は、入力ディレクトリと同じ場所に保存されます。

## スクリプトの使い方
### スクリプトの実行
スクリプトを以下のように実行します。

```bash
python3 convert_md_to_pdf.py
```
スクリプトは、config.json から指定されたディレクトリを基に、MarkdownファイルをPDFに変換します。

### 追加機能
- PDFファイルがすでに存在する場合のスキップ: 同名のPDFファイルがすでに存在する場合、そのファイルの変換はスキップされます。
- 出力ディレクトリの自動作成: 出力ディレクトリが存在しない場合、自動的に作成されます。
## スクリプトの動作
- 設定ファイル (config.json) を読み込み、input_directory と output_directory を取得します。
- 指定された入力ディレクトリ内のすべてのMarkdownファイル (.md) を検索します。
- 各MarkdownファイルをHTMLに変換し、そのHTMLをPDFに変換します。
- 出力先ディレクトリにPDFファイルを保存します。もしすでに同名のPDFファイルが存在する場合、そのファイルの変換はスキップされます。
## 注意点
- 出力ファイルがすでに存在する場合、PDFファイルの生成はスキップされます。変更を反映させたい場合は、既存のPDFファイルを削除して再実行してください。
- このスクリプトは、ホームディレクトリを基準に相対パスを指定します。config.json で指定したパスに従って、入力ディレクトリと出力ディレクトリを設定してください。
