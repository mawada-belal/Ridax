# 🦴 Smart Fracture Triage

A web page that sorts hand & wrist X-rays by fracture suspicion, so suspected fractures reach the doctor first.
Everything runs **inside the browser** — the image never leaves the device.

🔗 **Live demo:** https://radix-triage.pages.dev

Built by **Team Radix** for the *AI in Healthcare Hackathon* — Riyadh Elm University (CTB Club), Track 1.

## The idea

**The problem.** In a busy emergency department, X-rays are usually read in the order they arrive. A child with a real wrist fracture can wait behind several normal images, and subtle fractures are easy to miss when the radiologist is under pressure.

**Our solution.** Ridax does not replace the doctor — it reorders the queue. Every uploaded X-ray is scored by an AI model and given a priority level:

| Level | Meaning | What happens |
|---|---|---|
| 🔴 Red | High fracture suspicion | Goes to the top of the list and triggers the automation |
| 🟡 Yellow | Uncertain | Reviewed after red cases |
| 🟢 Green | Probably normal | Reviewed last |

The doctor sees *why* the model is suspicious (Grad-CAM heat map + YOLO boxes on the fracture), can ask the AI assistant to explain the numbers, and then records the final decision.

### Why n8n?
A real deployment would plug Ridax into the hospital's own systems (HIS / RIS / PACS) so results reach the worklist, trigger alerts and are stored in the patient record. We don't have access to a hospital system for this prototype, so **n8n stands in for it**: it receives every result, decision and review event exactly as a hospital system would, sends back a summary, and can alert the doctor and log the case. This lets the model run end to end as a complete workflow instead of a standalone demo. In production, the n8n webhook would be replaced by (or connected to) the hospital's integration interface, e.g. HL7 / FHIR, without changing the model.

### Workflow

1. **Upload** — the technician uploads a hand/wrist X-ray.
2. **Analyse** — the classifier, Grad-CAM and YOLO run locally in the browser.
3. **Prioritise** — the case gets a red / yellow / green level from the thresholds in `config.json`.
4. **Automate** — the result (numbers only, never the image) is sent to n8n, which returns a short summary.
5. **Review** — the doctor opens the case, can ask the assistant, and records the decision.

```mermaid
flowchart LR
    A[X-ray upload] --> B[Browser: DenseNet121 + Grad-CAM + YOLOv8]
    B --> C{Priority level}
    C -->|JSON result, no image| D[n8n webhook]
    D -->|summary| E[Case card]
    C --> E
    E --> F[AI assistant via Cloudflare Worker + Gemini]
    E --> G[Doctor decision]
    G -->|doctor_decision event| D
```

## What's inside
| Part | Details |
|---|---|
| Classifier | DenseNet121 (transfer learning + fine-tuning), 384×384, TTA — TensorFlow.js (`model/`) |
| Explainability | Grad-CAM heat map computed in the browser |
| Localisation | YOLOv8s fracture boxes — ONNX Runtime Web (`yolo/`, split in four parts) |
| Settings | `config.json`: decision threshold and the red / yellow / green levels (chosen on validation) |
| Automation (hospital-system stand-in) | Each result is POSTed as JSON to an n8n webhook; the `summary` returned is shown under the case (`n8n/`) |
| AI assistant | Chat that explains results using the open case's numbers (never the image). Runs through a Cloudflare Worker that holds the Gemini key (`worker/`); demo replies until it's connected |
| Interface | Arabic / English, light / dark mode toggle, works on mobile |

## Results (test set: 2,960 images from patients the model never saw)
- **Classifier:** AUC 0.969 · Accuracy 92.0% · Recall 92.8% · Precision 95.0% · Specificity 90.6% · F1 0.939
- **YOLO:** mAP50 0.936 · Precision 91.4% · Recall 87.0%

Data: GRAZPEDWRI-DX (Nagy et al., *Scientific Data* 9, 222, 2022), split by patient 70/15/15 with no patient in two splits.

## n8n automation

n8n acts as a **stand-in for the hospital system** (see [Why n8n?](#why-n8n)).

The page sends every event to the URL in `config.json` → `webhook_url`:

```json
"webhook_url": "https://radix-triage.app.n8n.cloud/webhook/fracture"
```

### Webhook payload
```json
{"event":"new_case","case_id":5,"result":"fracture","confidence":0.91,"level":"red","uploaded_at":"2026-11-28T16:05:00+03:00"}
```
Also sent: `reviewed` and `doctor_decision` events. The webhook replies with `{"summary": "..."}`, which is shown under the case.

### Setup (about 5 minutes)
1. Open your n8n instance and create a new workflow.
2. Open `n8n/workflow.json`, copy its contents, and paste (Ctrl+V) into the empty canvas. You get three nodes:
   **Webhook** (`POST /fracture`, CORS `*`) → **Build Summary** (Code) → **Respond to Webhook**.
3. Click **Active / Publish**. The production URL (`/webhook/…`) only answers while the workflow is active; the `/webhook-test/…` URL only works while "Listen for test event" is on.
4. Put the production URL in `config.json` → `webhook_url`.
5. Test it:
   ```bash
   curl -X POST https://radix-triage.app.n8n.cloud/webhook/fracture \
     -H "Content-Type: application/json" \
     -d '{"event":"new_case","case_id":5,"result":"fracture","confidence":0.91,"level":"red"}'
   ```
   Expected reply: `{"summary":"..."}` — a one-line summary of the case (case number, result, confidence and priority level).

> The browser calls the webhook directly, so **Allowed Origins (CORS)** on the Webhook node must allow your site (`*` or `https://radix-triage.pages.dev`). Without it the request is blocked and no summary appears.

### Optional extensions
After the Webhook node you can add:
- an **IF** node on `level = red` → **Telegram / Gmail** to alert the on-call doctor;
- a **Google Sheets** node to log every case and decision for later audit.

## AI assistant setup
See `worker/README.md` (Gemini key + free Cloudflare Worker, about 7 minutes). Then add `"assistant_url": "https://….workers.dev"` to `config.json`.

## Run locally
Any static server, e.g. `python -m http.server` in this folder, then open `http://localhost:8000`.

> ⚠️ Educational model, not for clinical use. The final decision is always the doctor's.
