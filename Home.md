# TENNIS STATS
## Skład zespołu: 
▪ Urszula Nebelska<br>
▪ Rushana Abdukhamidova<br>
▪ Weronika Wolska<br>
## Cel projektu: 
Celem projektu jest stworzenie mobilnej aplikacji z systemem operacyjnym typu Android. 
Zadaniem danej aplikacji jest prowadzenie statystyk w trakcie rozgrywania meczu tenisa 
ziemnego, monitorowanie wyniku punkt po punkcie oraz liczenie czasu całej rozgrywki. Aplikacja 
jest skierowana szczególnie do trenerów oraz podopiecznych zawodników tenisa ziemnego. 
 
## Główne założenia:
Aplikacja ma pozwalać stworzyć nowy mecz, w oparciu o który będą prowadzone 
statystyki oraz przeglądać wcześniej dodane mecze wraz z wynikami i statystykami. W trybie 
tworzenia nowego meczu użytkownik wprowadza dane obu konkurujących ze sobą zawodników 
(imiona i nazwiska) oraz miejsce rozgrywania danego meczu. Następnie użytkownik wskazuje 
który z zawodników rozpoczyna grę. Na początku każdego punktu aplikacja pokazuje kto w danym 
momencie serwuje. Aplikacja każdorazowo sugeruje możliwe zakończenia punktu w zależności 
od tego czy punkt zakończył się tuż po serwisie czy w trakcie wymiany. Wynik oraz czas są 
pokazywane przez cały czas rozgrywki. W każdym momencie wprowadzania danych istnieje
możliwość cofnięcia się o jeden lub więcej ruchów, a także możliwość powrotu do menu głównego. 
Każdorazowo po wprowadzonej zmianie aplikacja zapisuje dane rozgrywki. Po zakończeniu 
meczu wyświetlany jest komunikat o ostatecznym wyniku i razem z nim dwie możliwości: 
zobaczenie statystyk meczu i powrót do menu głównego. 
W trybie przeglądania wprowadzonych wcześniej meczów użytkownik ma możliwość 
przeglądania statystyk wybranego meczu wraz z wynikiem lub usunąć zapisany mecz 
bezpowrotnie. Mecze ustawione są w kolejności od najpóźniej wprowadzonych (najnowszych) do 
najwcześniej wprowadzonych (najstarszych)
## Zasady wprowadzania danych:# 
Na początku każdego punktu do wyboru jest 5 możliwości: as („Ace”), błąd z serwisu („Fault”), 
piłka bezpośrednio wygrana z odbioru osobno z forehandu i backhandu („Forehand Return 
Winner”, „Backhand Return Winner”), błąd z odbioru („Backhand Return Error”,„Forehand Return 
Error”) oraz piłka w grze („Ball In Play”). Wybór asa, winnera lub błędu z returnu powoduje 
bezpośrednie przyznanie punktu odpowiedniej osobie i powrót do tych samych możliwości 
zakończenia kolejnego punktu. W przypadku wyboru błędu z serwisu wyświetlana jest dodatkowa 
informacja o drugim serwisie, przy powtórnym wyborze błędu z serwisu punkt automatycznie 
jest naliczany osobie odbierającej. Wybór opcji „Ball In Play” powoduje wyświetlenie kolejnych 
opcji zakończenia punktu przez obu zawodników: piłka bezpośrednio wygrana („Winner”), błąd 
wymuszony („Forced Error”), błąd niewymuszony („Unforced Error”).
Użytkownik aplikacji po wciśnięciu odpowiedniej opcji zostaje zapytany o to czy piłka została 
zagrana z forehandu czy backhandu oraz typ zagrania: piłka z końca kortu („Ground”), slajs 
(„Slice”), wolej („Volley”), smecz („Smash”), lob („Lob”) oraz skrót („Dropshot”). Po wyborze 
odpowiedniego zakończenia punktu aplikacja przyznaje punkt odpowiedniej osobie i powraca do 
możliwości zakończenia punktu tuż po serwisie.
 
## Podsumowanie statystyk: 
Statystyki z meczu są dostępne tuż po zakończeniu wprowadzania danych w meczu lub 
w trybie przeglądania meczów. Statystyki są prowadzone dla obu zawodników jednakowo i są 
rozdzielone na dwie sekcje: serwis i return („Serve & Return”) oraz pozostałe („Others”). 
W pierwszej sekcji widnieją informacje o ilości zdobytych punktów w meczu („Total Points”), 
zagranych asów („Aces”), podwójnych błędów serwisowych („Double Faults”), procencie 
trafionego pierwszego i drugiego serwisu („1st Serve In”, „2nd Serve In”), ilości zagranych piłek 
bezpośrednio wygranych z returnu odpowiednio z forehandu i backhandu („Return Winners FH”, 
„Return Winner BH”) oraz ilości błędów z returnu („Return Errors FH”, „Return Errors BH”). 
Druga sekcja jest rozdzielona dodatkowo na dwie kolumny dla każdego zawodnika: forehand 
(„FH”) i backhand („BH”). Następnie tabla jest rozdzielona na 3 kategorie: piłki bezpośrednio 
wygrane („Winners”), wymuszone błędy („Forced Errors”) i niewymuszone błędy („Unforced 
Errors”). Każda kategoria jest dodatkowo podzielona na możliwe zagrania: piłki zagrane z końca 
kortu („Ground”), slajs („Slice”), wolej („Volley”), smecz („Smash”), lob („Lob”) oraz skrót 
(„Dropshot”) i w każdej komórce widnieją ilości odpowiednich zagrań