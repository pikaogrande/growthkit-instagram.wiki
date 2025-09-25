Welcome to the growthkit-instagram wiki!
from zipfile import ZipFile
from io import BytesIO

# Conteúdo dos arquivos
index_html = """COLE AQUI O index.html QUE TE PASSEI"""
styles_css = """COLE AQUI O styles.css QUE TE PASSEI"""
script_js = """COLE AQUI O script.js QUE TE PASSEI"""

# Criar zip
with ZipFile("growthkit-site.zip", "w") as zipf:
    zipf.writestr("index.html", index_html)
    zipf.writestr("styles.css", styles_css)
    zipf.writestr("script.js", script_js)

print("Arquivo ZIP criado: growthkit-site.zip")
