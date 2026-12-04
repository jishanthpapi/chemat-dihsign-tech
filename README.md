# Chemystery

*Four seats. One die. A secret compound tucked into a taco shell.*

Your taco says **Calcium carbonate**. You already hold both Reactants and a Stirring rod. A Beaker would complete the set. You have ten pesos, and making the compound costs nine. Do you spend your last spare peso on a face-down Apparatus nacho, or ask the player across the table for a trade?

![Four Chemystery cards rendered by the game. Calcium chloride is printed on a green-rimmed nacho, Beaker on a red-rimmed nacho, Quick Experiment on a churro wrapper, and Calcium carbonate on a taco shell.](docs/art/chemystery-food-cards.png)

Chemystery is a multiplayer chemistry card game for two to four players. Collect the cards named on your Task, pay its creation fee, and earn Match Points. Reach ten to secure a place. If you still owe a loan, your score freezes at ten while you play out the debt.

## Read the table

| Piece | What it does |
| --- | --- |
| **Lime nacho · Reactant** | A molecule mark identifies this deck. One peso draws a card into your guacamole bowl. |
| **Salsa nacho · Apparatus** | A beaker mark distinguishes the second nacho pile even at a distance. One peso draws equipment into your salsa bowl. |
| **Churro wrapper · Action** | Two pesos buy an Action. Playing it from your chocolate bowl costs another two and queues its effect. |
| **Taco shell · Task** | Open your private rack to read the compound, its required cards, its creation fee, and its points. |
| **Peso coin · Currency** | Your wallet pays for cards and compounds. The piggy bank holds savings. Depositing three moves three into savings and takes four from your wallet. |

**A round has three beats.** Each regular turn starts with an automatic six-sided income roll. After everyone takes a turn, queued Actions resolve in order by group: Defence, Attack, then Good and Chaos together in play order. During the shared Reaction phase, each eligible player gets an opportunity to create a compound. For the taco pictured above, the game checks for Calcium chloride, Sodium carbonate, a Beaker, a Stirring rod, and nine pesos before awarding one Match Point. [Card catalog](data/catalog.json) · [Rulebook mapping](docs/RULEBOOK_MAPPING.md)

## Under the table

The Flutter app owns the camera and draws the pieces. The Python server owns the shuffled decks, die, balances, turn clock, and decisions. Rotating the table changes which mat is nearest you. Only a server command can move a peso or pass the turn.

```mermaid
flowchart LR
    A["Player A · Flutter"] -->|"Buy Apparatus"| API["FastAPI · authenticated command"]
    API --> S["Store · version, deadline, receipt"]
    S --> M["Match · whose turn?"]
    M --> E["Engine · price, draw, hand"]
    S -->|"Commit match and receipt together"| DB[("SQLite")]
    API -->|"Broadcast after commit"| V["Match.snapshot(viewer)"]
    V -->|"Card name and balance"| A
    V -->|"Deck family and public balance"| B["Player B · Flutter"]
```

### Follow one peso through the code

1. **Tap the salsa nachos.** Opening the market costs nothing. Confirming the purchase calls `c.command('buy', {'kind': 'apparatus'})`. The client saves a pending request containing a unique ID and the match version it saw, then posts it to the match endpoint. [Table scene](mobile/lib/app/table_scene.dart) · [AppController.command](mobile/lib/app/controller.dart)
2. **Check the receipt.** FastAPI authenticates the player. Inside a SQLite transaction, `Store.command` checks membership, prior receipts, the expected version, and the server deadline. If a connection drops after a successful purchase, retrying the same ID and intent returns the current snapshot with a duplicate flag. The buyer keeps the first draw and pays once. [API routes](backend/chemat/api.py) · [Store.command](backend/chemat/store.py)
3. **Draw the card.** `Match.command` dispatches to `Game.buy`. The engine checks the turn, price, balance, and deck supply, then draws a card, charges one peso, and adds the card to the buyer’s hand. The match synchronizes card-instance IDs so two identical Beakers can still be selected separately. A rejected command restores the previous state, including the random generator. [Match scheduler](backend/chemat/match.py) · [Game engine](backend/chemat/engine.py)
4. **Show each seat its own view.** The server commits the result and builds a separate snapshot for each connected player. The buyer sees “Beaker.” A peer sees an Apparatus purchase and the public balance. Flutter applies the confirmed version and animates the card and coin. Reconnecting loads the current private view, including any decision still awaiting that player. [Snapshot and broadcast](backend/chemat/api.py) · [Client synchronization](mobile/lib/app/controller.dart)

### Where to make a change

| If you want to change… | Start here |
| --- | --- |
| The shape of a taco, the name on a wrapper, or the stamp on a coin | [Food-card widgets and painters](mobile/lib/app/food_cards.dart). Card names are Flutter text over painted shapes, so the same art works for every catalog entry. |
| What opens when you tap a bowl, rack, or piggy bank | [Round panels](mobile/lib/app/round_panel.dart). These read the viewer’s hand, recipe, and server-supplied legal commands. |
| A card definition or recipe | [Reviewable catalog](data/catalog.json) and [catalog build script](scripts/build_catalog.py). The server reads the [bundled copy](backend/chemat/catalog.json). |
| An Action, loan, mini-round, or finishing rule | [Match](backend/chemat/match.py). This layer schedules effects, tracks pending choices, and applies the rules across turns. |
| What survives closing the app or restarting the server | [Mobile storage](mobile/lib/core/storage.dart) handles local profile metadata and credential storage. The [server store](backend/chemat/store.py) persists matches, receipts, and results. |

## Run a local table

Use Python 3.11+ and the project’s Flutter 3.50.0 / Dart 3.14.0 toolchain. From the repository root, with a Python virtual environment active, start the server:

```sh
python -m pip install -e ".[test]"
python -m uvicorn chemat.api:app --app-dir backend --host 127.0.0.1 --port 8000
```

In a second terminal, launch the app on an Android emulator. The emulator reaches the host machine at `10.0.2.2`. Release builds require HTTPS. Use one server worker for deployment because WebSocket subscriptions live in process memory. [Local API explorer](http://127.0.0.1:8000/docs) · [Deployment guide](docs/DEPLOYMENT.md)

```sh
cd mobile
flutter pub get
flutter run --dart-define=BACKEND_URL=http://10.0.2.2:8000
```

## Test a dropped connection

From the repository root, `python scripts/run_two_client_ui.py` drives two independently authenticated Flutter clients through a match. It interrupts a socket, restarts the backend against the same database, compares the players’ results, and checks persisted awards. Screenshots, logs, and the JSON report land in `reports/two-client-ui/`. [Two-client harness](scripts/run_two_client_ui.py)

For quicker checks, run `python -m pytest -q` at the root. In `mobile/`, run `flutter analyze` and `flutter test --concurrency=1 test/game_widgets_test.dart test/widget_test.dart`. On Windows, run Flutter test commands sequentially to avoid locking the native SQLite test DLL. For read-only generated caches in a OneDrive checkout, run `./scripts/prepare_flutter_build.ps1` before switching build targets.

The two-client harness uses Flutter’s desktop test renderer. Earlier storage, authentication, and restart checks also ran on one Samsung Android 16 phone. The latest food-card UI has widget coverage at phone and tablet sizes. Two-device Android completion and iOS behavior still need physical-device verification. [Native acceptance](docs/NATIVE_ACCEPTANCE.md) · [Project handoff](docs/PROJECT_HANDOFF.md)
