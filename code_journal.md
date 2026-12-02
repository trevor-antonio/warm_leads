## 2026-10-28 — Warm Leads (reverse engineering, day 2)

~30 min. No new code today; a read-through-and-annotate session.

What I did:
- Walked through backend/app/config.py and db.py line by line and added
  my own comments to get_db().

What I learned:
- config.py: BaseSettings is a subclass of Pydantic's BaseModel. Same
  type validation, plus it auto-fills fields from env vars / .env. Same
  secrets pattern I set up in Driftline today, just read by Python
  instead of Docker Compose. `settings = Settings()` creates ONE settings
  object the rest of the app imports.
- Using SQLite here, not Postgres. The API key is still blank; no paid
  LLM calls until the integration step. Cost estimate when I get there:
  fractions of a cent per chat on Haiku. A local model is fine for
  plumbing tests.
- db.py uses SQLAlchemy (an ORM; writes the SQL for me):
  - engine = the phone line to the DB (set up once);
    session = one phone call. SessionLocal is the session factory.
  - autocommit/autoflush=False: nothing saves until db.commit()
    (draft vs. send).
  - check_same_thread=False: SQLite threading quirk, needed because
    FastAPI can use other threads.
  - class Base(DeclarativeBase): pass = empty parent class my tables
    will inherit from.
  - get_db() (load-bearing): `yield` hands a session to a route;
    `finally: db.close()` always cleans up. Library-book checkout.
- Corrected myself: underscores don't mean "variable";
  create_engine is a function.

Depth decision:
- Recognition-level on SQLAlchemy for this freelance app; save deep DB
  work for Driftline.

Next session:
- models.py (tables inheriting from Base), then main.py and
  Depends(get_db) = FastAPI dependency injection.