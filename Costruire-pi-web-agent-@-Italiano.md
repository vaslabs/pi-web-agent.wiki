Per costruire pi-web-agent: Avrete bisogno di:

yuicompressor.jar - inserirlo nella vostra directory home.

Clonare il progetto o scaricare la zip.

Se si clonato il ramo variazione progetto altrimenti estrarre la zip.

Modificare il _main_part1.htm nella directory template, rimuovere tutte le linee ad eccezione

> \<link rel = href "stylesheet" = "// code.jquery.com/ui/1.11.0/themes/smoothness/jquery-ui.min.css"\>

> \<script src = "// code.jquery.com/ui/1.11.0/jquery-ui.min.js"\> \</ script\>
dal tag \<html\> fino al \<! - [if lt IE 8]\> (escluso)

build.sh Run

install.sh Run

È ora possibile controllare tutte le modifiche e tornare al ramo principale (se si lavora con git) altrimenti non è necessario il contenuto zip dopo l'installazione.