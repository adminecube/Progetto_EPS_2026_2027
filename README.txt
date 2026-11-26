================ Requisiti di sistema ==========================================
- Java Development Kit (JDK) versione 15 o superiore
  installato sul sistema e configurato nella variabile d'ambiente PATH.

================ Avvio tramite file JAR ========================================
Nei sistemi in cui l'estensione .jar è associata a Java, è possibile avviare il
programma facendo doppio clic su LabManager.jar.
In alternativa, è possibile avviarlo tramite terminale:
1. Aprire il terminale e posizionarsi nella cartella "Eseguibili" in cui si
   trova LabManager.jar.
2. Eseguire il comando:
   java -jar LabManager.jar

Su Windows, è inoltre possibile avviare l'applicazione facendo doppio clic
sullo script AvviaLabManager.bat presente nella stessa cartella.

================ Esecuzione della suite di test ================================
Nella cartella "Eseguibili" è presente anche TestRunner.jar per l'esecuzione
dei test automatici, avviabile da terminale con:
   java -jar TestRunner.jar
(oppure su Windows tramite doppio clic sul relativo script .bat).