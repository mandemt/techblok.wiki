## Hoe verkrijgt de browser bestanden van de server

De browser doet een request. Bijvoorbeeld een video, wat plaatjes en een HTML pagina.
De server serveert de aanvraag weer terug aan de client.

Dit gaat via HTTP (Hyptertext Transfer Protocol) en kan textbestanden doorsturen maar ook afbeeldingen.

Het opvragen gaat via een URL. Een URL bestaat uit:
* protocol: http, https (veilig)
* subdomain: test.
* domain: example(.com)
* port: :3000
*  path: /users
*  query: /search?q=test
*  fragment: #jfdf

request: URL

Response: HTML page

HTTP response geeft ook het content-type aan. Dit staat in de header van het response.
Responses hebben codes. 200 geeft aan dat het succesvol is gegaan.

404 is een error.

Bron: [https://www.youtube.com/watch?v=IS3HRyUXJX0](https://www.youtube.com/watch?v=IS3HRyUXJX0)