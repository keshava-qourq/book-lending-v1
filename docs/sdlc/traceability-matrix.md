# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Tests | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with email and password | US-001 | 1 | POST /auth/signup, api, spa, users | backend/app/auth.py, backend/app/config.py, backend/app/main.py, backend/app/models.py, backend/app/routers/auth.py +12 more | 36c8438, 33fa73a | delivered | not run | 4/4 tested · 4/4 passing | b1250c78dd81 |
| US-002 | EPIC-001 | Sign in and sign out | US-002 | 1 | POST /auth/signin, POST /auth/signout, api, spa, users | backend/tests/integration/test_auth_session.py | e9e5caa, 33fa73a | delivered | not run | 5/5 tested · 4/5 passing | b1250c78dd81 |
| US-003 | EPIC-002 | Add a book | US-003 | 1 | POST /books, api, books, spa | backend/app/main.py, backend/app/routers/books.py, backend/tests/integration/test_add_book.py, backend/tests/unit/test_add_book.py, backend/tests/unit/test_books.py +8 more | e9e5caa | delivered | succeeded | 2/2 tested · 2/2 passing | b1250c78dd81 |
| US-004 | EPIC-002 | Edit a book | US-004 | 1 | GET /books/{book_id}, PUT /books/{book_id}, api, books, loans, spa | backend/tests/integration/test_edit_book.py, backend/tests/unit/test_edit_book.py | e9e5caa | delivered | succeeded | 3/3 tested · 2/3 passing | b1250c78dd81 |
| US-005 | EPIC-002 | Delete a book | US-005 | 1 | DELETE /books/{book_id}, api, books, loans, spa | backend/tests/integration/test_delete_book.py, backend/tests/unit/test_delete_book.py | e9e5caa | delivered | succeeded | 2/2 tested · 2/2 passing | b1250c78dd81 |
| US-006 | EPIC-003 | Search books by title or author | US-006 | 2 | GET /books, api, books, spa | frontend/e2e/search.spec.ts, frontend/src/screens/Books.tsx, frontend/src/screens/BooksSearch.test.tsx | 9a0477b | planned | not run | 3/3 tested · 3/3 passing | b1250c78dd81 |
| US-007 | EPIC-003 | Browse available books | US-007 | 2 | GET /books, api, books, spa | — | 9a0477b | skipped | not run | 2/2 tested · 2/2 passing | b1250c78dd81 |
| US-008 | EPIC-004 | Borrow a book | US-008 | 2 | POST /books/{book_id}/borrow, api, books, db, loans, spa | frontend/e2e/borrow.spec.ts, frontend/src/screens/Books.tsx, frontend/src/screens/Borrow.test.tsx | — | planned | not run | 4/4 tested · 1/4 passing | b1250c78dd81 |
| US-009 | EPIC-004 | Mark a loan returned | US-009 | 2 | POST /loans/{loan_id}/return, api, books, loans, spa | backend/tests/integration/test_return_loan.py, frontend/e2e/return.spec.ts, frontend/src/screens/Dashboard.tsx | — | planned | not run | 3/3 tested · 1/3 passing | b1250c78dd81 |
| US-010 | EPIC-005 | See my current loans | US-010 | 2 | GET /loans/me, api, books, loans, spa | frontend/e2e/dashboard.spec.ts, frontend/e2e/support/db.ts, frontend/src/screens/Dashboard.test.tsx, frontend/src/screens/Dashboard.tsx | 0c32ef8 | planned | not run | 3/3 tested · 3/3 passing | b1250c78dd81 |
| US-011 | EPIC-005 | See my overdue loans | US-011 | 2 | GET /loans/me, api, loans, spa | — | 0c32ef8 | skipped | not run | 3/3 tested · 3/3 passing | b1250c78dd81 |
| US-012 | EPIC-006 | Store users, books and loans | US-012 | 1 | api, books, db, loans, users | backend/tests/integration/test_data_model_schema.py, backend/tests/unit/test_data_model_columns.py | 3e4970f, 33fa73a | delivered | succeeded | 4/4 tested · 4/4 passing | b1250c78dd81 |
| US-013 | EPIC-007 | Setup and usage guide | US-013 | 2 | — | — | — | planned | not run | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
