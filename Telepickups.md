TEPI to skrót od teleporting pickups.

Jest to nazwa dla wdrożonego na FullServerze mechanizmu pickupów przenoszących graczy.

# Telepickup składa się z:
* punktu wejściowego, w którym umieszczany jest pickup (standardowo strzałka)
* opisu, opcjonalnie pokazywanego nad pickupem
* punktu wyjściowego, w który przenoszony jest gracz po wejściu w telepickup

Limit telepickupów jest zmienny i obecnie wynosi 400 elementów. Można go w dowolnej chwili podnieść, lecz wymaga to rekompilacji gamemodu i ogólnie wpływa negatywnie na prędkość jego działania. Warto dbać o to, aby telepickupów było jak najmniej.

# Dodatkowo:
* punkt wyjściowy ma określony interior oraz vw - domyślnie 0,0.
* punkt wejściowy ma określony interior oraz vw, oba te pola mogą przyjąć wartość -1 i wtedy znajdują się w każdym interiorze i/lub wirtualnym świecie.
* telepickup może posiadać ograniczeine do danego gangu - członkowie innych gangów, lub członkowie bez gangu nie bedą mogli z niego skorzystać
* telepickup może posiadać ograniczenie rangi - np. od moderatora wzwyż, od admina wzwyż itd.


# EDYCJA:
Edycja telepickupów może odbywać się w bazie danych, do której mają dostęp rconi.
Oprócz tego istnieje kilka komend usprawniających ich edycję i umożliwiających dokonanie części operacji na nich. Są to:

(komendy są dostępne tylko dla rconów oraz maperów)

/tepireload - przeładowuje wszystkie telepickupy (a także inne elementy: repi, mipi, tecp, itd.).

/addtepi <opis> - dodaje w miejscu, w którym stoi gracz telepickup o podanym opisie.

/tepitu <id> - ustawia punkt wyjściowy dodanego wcześniej telepickupu. Telepickupy muszą być przeładowane po dodaniu nowego

/rmtepi <id> - usuwa dany telepickup.

# Instrukcja dodawania nowego telepickupa:

1. Idziecie w miejscie gdzie ma być telepickup, wpisujecie /addtepi <opis>

2. Na ekranie pojawia sie ID dodanego tepi, zapamiętujecie je i wpisujecie /tepireload.

3. Idziecie w miejsce gdzie ma być punkt wyjściowy, wpisujecie /tepitu <id>.

4./tepireload i gotowe.

# Uwagi:

Używając komendy /tepitu lub /rmtepi zwracajcie szczególną uwagę na podawanie prawidlowych id. Jeśli podacie ID innego pickupu, to ten inny zostanie zmieniony! Jeśli zaistnieje taka sytuacja, to powiadomcie o niej RCONa, aby mógł to szybko naprawić.

Opis telepickupu musi być taki, aby RCON mógł go łatwo rozróżnić w bazie danych. Zamiast więc np. 'wejście' podawajcie 'budynek gangu'.

Aby poznać ID telepickupu, należy wpisać komendę /tepireload cokolwiek - załadują się one wtedy wraz z identyfikatorami dołączonymi do opisu.

Tylko rcon może włączyć pokazywanie się napisu nad pickupem, zmienić kolor napisu bądź symbol telepickupu, ograniczyć dostęp do danego gangu lub rangi. Jeśli chcecie przekazać mu taką prosbę, spiszcie wszystkie ID telepickupów których ma dotyczyć ta zmiana.

Proszę, pamietajcie aby nie szaleć z ładowaniem telepickupów na serwer, używajcie tego w granicach rozsądku.