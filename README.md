1. Cyber-Sentinel: Platformă de IDS și Network Fingerprinting
Aceasta este o platformă care monitorizează sănătatea cibernetică a rețelei tale.

Ce face: Scanează pachetele din rețea și creează un „Geamăn Digital” al topologiei tale. Dacă un dispozitiv nou apare sau unul existent începe să comunice suspect, platforma te alertează.

Componente Practice:

Data Source: Tshark (varianta CLI a Wireshark) sau Nmap rulate prin Python.

Backend: FastAPI (Python) care procesează MAC-urile și IP-urile.

Bază de date: InfluxDB (stochează istoricul traficului).

Vizualizare (Twin): Un grafic de noduri (Network Graph). Dispozitivele sigure sunt verzi, cele necunoscute sunt galbene, iar cele care scanează porturi devin roșii și „pulsează”.
