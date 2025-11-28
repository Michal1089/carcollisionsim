🚗 Car Collision Simulator

Prosty projekt napisany w HTML, CSS i JavaScript, który umożliwia sterowanie samochodem za pomocą klawiatury oraz wykrywanie kolizji z postaciami umieszczonymi na planszy.
Po zderzeniu wyświetlany jest komunikat o potrąceniu.

📌 Funkcje projektu

🚘 Sterowanie samochodem za pomocą klawiszy strzałek

⬆️ – ruch w górę

⬇️ – ruch w dół

⬅️ – ruch w lewo

➡️ – ruch w prawo

🧍 Statyczne postacie rozmieszczone na mapie

💥 Wykrywanie kolizji z wykorzystaniem getBoundingClientRect()

⚠️ Zatrzymywanie ruchu, gdy samochód dotknie osoby

🔔 Komunikat alertu po zderzeniu: "Potrąciłeś osobę!"

🧠 Jak działa kolizja?

Zanim samochód zmieni pozycję, kod najpierw:

Oblicza przyszłą pozycję

Ustawia ją na chwilę „testowo”

Sprawdza kolizję z każdą osobą

Cofnięta zostaje pozycja testowa

Jeśli nie było zderzenia — dopiero wtedy ruch zostaje wykonany

Dzięki temu kolizja jest wykrywana dokładnie w momencie zetknięcia obiektów.

📂 Struktura projektu
/projekt
│
├── index.html
├── img/
│   ├── car.png
│   └── person.png

▶️ Uruchomienie

Projekt nie wymaga żadnego serwera ani instalacji.

Wystarczy otworzyć plik:

index.html


w dowolnej przeglądarce (Chrome, Edge, Firefox).

🛠️ Technologie

HTML5

CSS3

JavaScript (ES6)

event listener keydown

manipulacja stylem elementów

funkcja kolizji getBoundingClientRect()