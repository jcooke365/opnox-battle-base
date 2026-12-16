# Operation NOX: Battle-Base

A classroom leadership game for ALS Mission Week. Two nations of up to 10 players each join on their phones with a QR code or a 4-letter code, plan a forward operating location, then defend it in Battle-Base rounds. Commander's intent, mission command, ACE and Mission Ready Airmen decide who holds.

**Play:** open the GitHub Pages link for this repository on the projector computer and tap **Host a game**. Students scan the QR code.

The whole game is `index.html`. The instructor's browser runs the game, and phones talk to it through a free public relay (MQTT over secure WebSockets, with three backup servers), so there is no server or account to set up. Game messages pass through that public relay, so keep names to rank and last name.

## Run a session
1. On the projector, tap **Host a game**.
2. Students scan the code, enter their name and pick Nythera or Vornak.
3. **Start planning** (about 10 min): commanders publish intent and staff 170 personnel; leads place facilities.
4. **Start Battle-Base:** rounds resolve on the timer. A wild card (one of 100) comes up every 3 rounds by default.
5. Debrief screen with scores, team stats and discussion questions.

Test once on the classroom network before class. If a network blocks the relay, phones on cellular data usually work.
