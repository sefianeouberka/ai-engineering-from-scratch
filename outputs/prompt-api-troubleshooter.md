# Prompt & API Troubleshooter

## 1. 404 NOT_FOUND (Invalid or Unavailable Model)
- **Cause:** Calling a deprecated/unavailable model ID or having a stale value in `LLM_MODEL`.
- **Diagnosis:** Run `for m in client.models.list(): print(m.name)` and clear stale env vars with `os.environ.pop("LLM_MODEL", None)`.
- **Fix:** Use a valid model ID supported by your key/endpoint.

## 2. Authentication / Missing Key Errors
- **Cause:** Secret not enabled for the notebook or not loaded into `os.environ`.
- **Diagnosis:** Verify Colab Secrets toggle is ON and `os.environ["GEMINI_API_KEY"]` is populated via `userdata.get("GEMINI_API_KEY")`.
- **Fix:** Load the secret before instantiating `genai.Client()` or sending raw HTTP headers.

## 3. Raw HTTP & JSON Parsing Issues
- **Cause:** Wrong endpoint path, missing `Content-Type: application/json`, unencoded payload, or wrong response key path.
- **Diagnosis:** Inspect status code, response body, and JSON keys (`candidates[0].content.parts[0].text` for Gemini).
- **Fix:** Encode payload with `.encode("utf-8")` and validate response structure before indexing.
