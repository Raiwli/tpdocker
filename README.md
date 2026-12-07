# QuickTicket

Depuis la racine du dépôt, lancez la billetterie et sa boîte de réception de test.

```bash
cd TP-Note-QuickTicket/quickticket
cp .env.example .env
docker compose up -d --build
docker compose ps -a
```

- Site sur [127.0.0.1:8080](http://127.0.0.1:8080).
- Boîte Mailpit sur [127.0.0.1:8025](http://127.0.0.1:8025).
- Le service ponctuel `seed` doit terminer avec le code 0.

`docker compose down` arrête la stack et conserve les données. Ajoutez `-v` pour supprimer les données de démonstration et repartir sur un catalogue initialisé.
