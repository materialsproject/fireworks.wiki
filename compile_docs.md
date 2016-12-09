# How to compile FireWorks docs
1. Make the changes to the docs/ folder of FireWorks (add/modify RST files)
1. Open a terminal and go to the docs/ folder. *do not do this in the root FireWorks folder*
1. Ensure you have `pip install Sphinx`ed in your local environment (conda/virtualenv)
1. Once inside the docs folder, type "sphinx-apidoc -o . -f ../fireworks; make html"
1. It will probably spit out some warnings ... no big deal
1. Find docs/_build/html and open up a web browser for your HTML (e.g. index.html)