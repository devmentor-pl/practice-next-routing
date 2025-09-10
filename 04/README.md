> :white_check_mark: *Jeśli będziesz mieć problem z rozwiązaniem tego zadania, poproś o pomoc na odpowiednim kanale na Slacku, tj. `s4e02-next-routing` (dotyczy [mentee](https://devmentor.pl/mentoring-javascript/)) lub na ogólnodostępnej i bezpłatnej [społeczności na Discordzie](https://devmentor.pl/discord). Pamiętaj, aby treść Twojego wpisu spełniała [odpowiednie kryteria](https://devmentor.pl/jak-prosic-o-pomoc/).*

&nbsp;

# `#04` Next.js: Ścieżkowanie

Przygotuj middleware, który będzie zapisywał w pliku `log.txt` (każda linia to nowe dane) informacje o dostępie do strony:
- termin (datę i czas), 
- adres odwiedzanej strony (ścieżka), 
- adres IP

> **Uwaga!** W *Next.js* middleware działa w tzw. Edge Runtime tj. w alternatywnym środowisku uruchomieniowym ([V8 isolates](https://www.ceamkrier.com/post/v8-isolates-the-future-of-serverless/)), co jest znacznie szybsze niż standardowe rozwiązanie. Niestety niesie to za sobą pewne ograniczenia np. brak dostępu do systemu plików. Dlatego to zadanie należy wykonać wykonując zapytanie (`fetch`) do endpointu, który zapisze wysłane dane w pliku. Aby w pełni wykorzystać zalety Edge Runtime, kod musi być uruchamiany na [edge locations](https://www.lastweekinaws.com/blog/what-is-an-edge-location-in-aws-a-simple-explanation/) – czyli serwerach CDN z możliwością wykonywania logiki – które obecnie oferują jedynie najwięksi dostawcy, tacy jak Vercel, Cloudflare, Netlify, Deno Deploy czy AWS. Edge locations to punkty obecności w globalnej sieci (PoP), które znajdują się najbliżej użytkownika i dzięki temu zmniejszają opóźnienia.

&nbsp;
> :no_entry: *Jeśli nie posiadasz materiałów do tego zadania tj. **PDF + wideo, projekt + Code Review**, znajdziesz je na stronie [devmentor.pl](https://devmentor.pl/workshop-next-routing)*

> :arrow_left: [*poprzednie zadanie*](./../03) | [*następne zadanie*](./../05) :arrow_right:
