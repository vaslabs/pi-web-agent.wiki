## Alcune linee guida di sviluppo, al fine di tenere il passo con gli ultimi cambiamenti pi-web-agent.

** Lo sviluppo di un nuovo modulo: **

1. Inserire il codice html in _ / usr / libexec / pi-web-agent / templates_. Denominarlo extensionname_controller.htm.
2. Posizionare i moduli Python non eseguibili in _ / usr / libexec / pi-web-agent / objects_
3. Posizionare il modulo di estensione (eseguibile) in _ / usr / libexec / pi-web-agent / cgi-bin / toolkit_
4. Inserire l'API del modulo di estensione nella stessa directory e il nome come il tuo modulo di estensione più _api. Per esempio, se ** ** extension_manager.py è proprio interno, il modulo api sarà ** extension_manager_api.py **.
5. Dal modulo principale di estensione (descritto a 4) importare il ** vista **, ** uscita ** e ** ** get_template dal quadro. (Vedere ** firewall_manager **, ** camera_manager ** e ** ** startup_manager moduli per gli esempi)
6. Invito ** get_template ('extensionname_controller') ** per ottenere il percorso del modello HTML.
7. Inviare il modello al client aprendo il file di modello, di inviare il contenuto a vista: view.setContent ('Il tuo titolo', File.read ()) ed infine chiamare uscita (vista, cgi.FieldStorage ())
8. Ogni altra funzionalità dovrebbe essere raggiunto attraverso l'API. L'API deve restituire una risposta JSON (con composeJS ** ** ** da HTMLPageGenerator ** modulo). Da tale risposta, sul lato client (e solo sul lato client) rendono il modello HTML con Javascript.

***

** Sviluppo moduli basati C **

Si consiglia di scrivere il vostro modulo in C per ottenere prestazioni ottimali. Ciò è possibile se il modulo soddisfa la seguente:

1. Tutto il codice html è memorizzato nella directory / modelli.

2. Il codice JavaScript sia in linea HTML o caricato da un file nella directory / css (consigliato)

3. HTML generato dinamicamente avviene solo sul lato client.

Da allora, l'unica cosa che il file C non viene letto da un file (il modello) e stamparlo utilizzando la[framework.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/etc/config/framework.c) metodi. È necessario posizionare il framework.c sotto / usr / libexec / pi-web-agent / etc / config / per compilare il modulo (vedi[index.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/cgi-bin/index.c) per esempio).

Il tuo API può essere scritto in C, se si sa come accedere ai dati necessari o con Python, ma per ottenere prestazioni ottimali trova il modo di farlo con C (vedi[live_info.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/cgi-bin/toolkit/live_info.c) per esempio API)