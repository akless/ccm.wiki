In diesem Tutorial wird eine Chat-Komponente entwickelt. Dabei wird gezeigt wie in _ccm_ mit _ccm_-Datenspeichern, HTML-Templates, CSS und Echtzeitkommunikation gearbeitet wird.

### Entwicklung der Datenstruktur ###
Eine _ccm_-Komponente visualisiert in der Regel eine Datenstruktur, deren Entwicklung bei der Umsetzung einer Komponente der erste Schritt ist. Da wir eine Chat-Komponente bauen wollen, repräsentiert die Datenstruktur den aktuellen Zustand eines Chats. Die erste Frage ist also, welche Informationen brauchen wir, um den aktuellen Zustand eines Chats zu rendern? Für einen einfachen Chat genügen uns neben einem eindeutigen Schlüssel die bisher im Chat gesendeten Nachrichten in Form eines einfachen Feldes, wobei wir für jede Nachricht deren Text und den Benutzernamen des Authors speichern. Der Datensatz zu einem Chat könnte also beispielsweise so aussehen:

```js
/** chat.json */
{
  key: "test",
  messages: [
    {
      text: "Hello, World!",
      user: "akless"
    },
    {
      text: "Congratulations! Your first ccm chat :)",
      user: "computer"
    }
  ]
}
```
