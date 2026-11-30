# Shor Lab Hardware

This website shows how a quantum algorithm can find factors of a number. You can try it in your browser and see the answer and a chart of the measurements.

## Try it in three steps

1. Open the [website](https://pp-u4oz.onrender.com/).
2. Click **Run Factor 15**. You don’t need an account or API key.
3. Wait for **15 = 3 × 5**. The chart shows how often each measurement appeared. The bars marked **expected** show where the algorithm predicts the peaks.

Want to see results from a real quantum computer? Scroll to **IBM hardware results** and click **Load hardware results**. To start a new IBM hardware run, you need IBM credentials or the site operator password.

## Run locally

```sh
python -m pip install -r requirements.txt
python shor_app.py
```

Open [localhost:8000](http://localhost:8000).

## Deploy on Render

Create a Web Service from this repository and select Docker as the runtime. Set `SHOR_PUBLIC=1` for public hosting. Visitors can supply their own IBM or BlueQubit credentials for live runs.

Set these optional variables in **Render → Environment** for managed IBM access. Keep their values in Render.

| Variable | Purpose |
| --- | --- |
| `IBM_QUANTUM_TOKEN` | IBM Cloud API key used by the server. |
| `IBM_QUANTUM_INSTANCE` | IBM Quantum instance CRN. Set it to the instance containing the job. |
| `SHOR_IBM_SHOWCASE_JOB` | ID of one completed IBM Executor job with measurement register `c`. Its backend name and top measurement counts become public. |
| `SHOR_IBM_OPERATOR_PASSWORD` | Long random password for the site operator. Set this to enable new hardware runs billed to the configured IBM account. |

Deploy after saving the variables. Visitors can view the configured job under **IBM hardware results**. To run a new job using the Render key, enter the separate **Site operator password** in **Experiment settings**, choose IBM hardware, and confirm the run. The site sends the operator password over HTTPS to the backend. The IBM key remains on the server.

## Share feedback

Open a [GitHub issue](https://github.com/PundalikBade/shor-lab-hardware/issues) with the backend, input, and expected and observed results. For classroom feedback, include the worksheet step where students got stuck. Omit API keys from reports.
