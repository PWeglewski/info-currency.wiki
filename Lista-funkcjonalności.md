# Co oferuje aplikacja?
- utworzenie konta własnego użytkownika
- logowanie po utworzeniu konta
- sprawdzenie aktualnego kursu wybranej waluty
- sprawdzenie historycznego kursu wybranej waluty
- sprawdzenie kursu waluty z podanego zakresu dat
- przelicznik walutowy 

# Walidowanie danych wejściowych
Kursy walut pobierane są na bieżąco poprzez API Narodowego Banku Polskiego. W dniach, w których giełda nie pracuje (soboty, niedziele, dni świąteczne) nie aktualizowane są kursy walut - nie ma więc tabel kursów z tych dni. Aplikacja potrafi zwalidować daty podawane przez użytkownika. Przy wyborze aktualnych kursów, wyświetlane są najnowsze kursy na dany dzień. Przy podaniu zakresu dat omijane są daty bez kursów i wyświetlane wyniki tylko dla tych dni, w których giełda pracowała.

