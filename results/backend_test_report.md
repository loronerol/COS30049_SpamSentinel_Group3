# Backend Test Case Report

## 1. Test objective

This test verifies the main happy-path flow of the SpamSentinel backend:

1. Register a new user.
2. Obtain an authentication token.
3. Access the active model endpoint.
4. Submit a profile-based spam prediction.
5. Confirm that the prediction appears in the user's history.
6. Delete the prediction.
7. Confirm that the history becomes empty.

## 2. Test implementation

The test case is implemented in [test_backend_flow.py](/backend/tests/test_backend_flow.py).

Test name: `test_register_model_check_history_and_delete`

The test uses the FastAPI `TestClient` fixture from [conftest.py](/backend/tests/conftest.py), which creates a fresh application and an in-memory SQLite database for isolation.

## 3. Test steps and expected results

| Step | Action | Endpoint or operation | Expected result |
|---|---|---|---|
| 1 | Send registration credentials | `POST /api/register` | HTTP 200; response contains a JWT token |
| 2 | Send the registration token | `Authorization: Bearer <token>` | Protected endpoint is accessible |
| 3 | Request model metadata | `GET /api/model` | HTTP 200; active version is `a2-final` |
| 4 | Submit a profile and 12 normal tweets | `POST /api/predictions` | HTTP 200 |
| 5 | Validate prediction output | Response body | Valid label and spam score between 0 and 1 |
| 6 | Read prediction history | `GET /api/predictions` | HTTP 200; exactly one prediction |
| 7 | Delete the prediction | `DELETE /api/predictions/{id}` | HTTP 204 |
| 8 | Read history again | `GET /api/predictions` | HTTP 200; empty list |

## 4. Test coverage

The test covers:

- User registration.
- JWT authentication.
- Protected route access.
- Active model retrieval.
- Profile-based prediction processing.
- Prediction response validation.
- Prediction history ownership and storage.
- Prediction deletion.

## 5. Execution

Run the test from the `backend` directory with the project virtual environment:

```powershell
cd backend
..\.venv\Scripts\python.exe -m pytest tests/test_backend_flow.py -q
```

Or use the documented virtual environment command:

```powershell
python -m pytest tests/test_backend_flow.py -q
```

## 6. Validation status

The test was created but could not be executed in the current session because the active Python interpreter reported:

```text
No module named pytest
```

The execution result should therefore be recorded as **Not executed**, not Passed or Failed, until pytest is available in the project environment.
