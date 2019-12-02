## comando "FOR"
il comando "for  si usa creando un file è modificarlo con nano con i comandi:
### for [nome da scegliere] in [parole a scelta]
### do
###  echo [nome specificato]
### done

(Nota, per scrivere più parole nello stesso file, basta usare ")

una volta salvato basta fare il comando:
### source [nome del file]
si ottiene le parole che avete scelto


# ESEMPIO
nano ciao.sh

for nome in "Mario Verdi" "Gianni Rossi" "Mirco Blu"

do 

echo $nome

done

(salva)

source ciao.sh 

(risultato)

Mario Verdi

Gianni Rossi

Mirco blu