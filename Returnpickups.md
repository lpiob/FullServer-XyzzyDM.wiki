Mechanizm returnpickups (w skrócie repi), to mechanizm pickupów, które pozwalają graczom powrót z interiorów, z których nie ma innych wyjść.

Stanowią one pewne uproszczenie mechanizmu [[telepickupów|TelePickups]], gdyż posiadają one zdefiniowane wyłącznie: położenie (x,y,z,interior,świat), id modelu pickupu, oraz opcjonalny opis. 

**W przypadku dodawania repi nie definiuje się miejsca, gdzie mają prowadzić**! Dzięki temu, jeden returnpickup, umieszczony w danym x,y,z,i i w każdym świecie może zastąpić wiele telepickupów, w przypadku gdy dany interior jest wykorzystywany w wielu miejscach ze zmiennym vw - przykładowo we wnętrzach domu, bądź też w interiorze użytkowym, np. restauracja.

Dobrze dodany repi może więc zastąpić setki [[telepickupów|TelePickups]] a co za tym idzie odciążyć gamemod.

# Skąd gamemod wie gdzie ma przywrócić gracza?

Informacja ta jest zapisywana podczas korzystania z [[telepickupów|TelePickups]]. Przy wejściu w każdy z nich, zapisywana jest pozycja gracza + odwrócony o 180 stopni kąt skierowania. Dodatkowo zapisywany jest interior, do którego zostanie przeniesiony gracz, aby uniknąć kolizji punktów wyjściowych.

W przypadku gdy gracz wejdzie w returnpickup, a gamemod nie wie skąd gracz przyszedł - zostanie wyświetlona informacja "zamknięte".

W związku z tym, repi można używać tylko w miejscach/interiorach, z których nie ma żadnych innych wyjść, nie ma żadnych innych repi oraz tepi.

# Definiowanie REPI

ReturnPickup można dodać w grze korzystając z komendy /addrepi (komenda RCON). Będzie on widoczny w grze po przeładowaniu elementów (/tepireload). REPI dodawana są do bazy danych do tabeli fs_returnpickups, gdzie można później je edytować i usuwać.