# Bulk Invoice Upload

A single-file HTML/JS tool for bulk-submitting invoices to the Q-DocSense
extraction API and tracking results.

## How to use

1. Open `bulk-invoice-upload.html` in a browser (double-click it — no server needed).
2. Confirm the **Base URL** field (defaults to `https://q-docsense.qbadvisory.com`).
3. Drag & drop or browse for invoice files (`pdf`, `jpg`, `jpeg`, `png`, `tiff`, `bmp`,
   max 50MB each).
4. Click **Upload & process**.
   - Files are automatically split into batches of 50 (the API's per-request limit)
     and sent to `POST /api/v1/extract/batch`.
   - Each returned `job_id` is then polled against `GET /api/v1/extract/{job_id}`
     every 2 seconds (configurable) until it reaches `completed`, `approved`, or `failed`.
5. Watch the results table update live — status, invoice number/vendor, total,
   and confidence score per file.
6. Export the full result set as **JSON** or **CSV** once jobs finish.

## Notes

- The API currently has authentication disabled, so no token is required. If
  auth is re-enabled later, add an `Authorization: Bearer <token>` header to
  the two `fetch()` calls in the script (`submitBatch` and `pollJob`).
- Invalid file types or oversized files are flagged in the queue and skipped
  automatically on upload (with a note in the log).
- CORS: since this file is opened directly from disk / a different origin
  than the API, the API server needs to allow cross-origin requests from
  wherever this file is served. If uploads fail with a network/CORS error in
  the browser console, check the API's CORS configuration or serve this file
  from an allowed origin.
