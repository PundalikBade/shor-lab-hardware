# Shor Lab Hardware

Explore Shor's factoring algorithm in a browser. Use the built-in simulator for a first run, then compare it with a noise model or a hardware run.

## Try the guided Factor 15 lab

Open the [hosted lab](https://pp-u4oz.onrender.com/) or run it locally. On a version that includes the guided lesson, select **Run Factor 15 lesson**. The lesson runs 1,024 local simulator shots with base 2 and needs no account or API key. The same run is available from the main form by setting the number to 15, the device to **Simulator on this server**, the base to 2, and shots to 1,024.

### 15-minute worksheet

1. Write down the first five values of 2ˣ mod 15, starting with x = 0. Predict the period from the first repeat.
2. Run the lesson. Record the main histogram outcomes and the period reported in the log. With 8 counting bits, the peaks are expected at 0, 64, 128, and 192. How does their spacing give the period?
3. Use the recovered period r to compute gcd(2^(r/2) − 1, 15) and gcd(2^(r/2) + 1, 15). Compare your factors with the app output.
4. Repeat the run. Compare the peak positions and the shot counts. Which should stay fixed?

<details>
<summary>Answer key</summary>

The sequence starts 1, 2, 4, 8, 1. The period is 4, which is also 256 divided by the peak spacing of 64. The two gcds are gcd(3, 15) = 3 and gcd(5, 15) = 5. Sampling can change the counts on each run while the expected peak positions stay fixed.

</details>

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

Deploy after saving the variables. Visitors can view the configured job under **IBM hardware results**. To run a new job using the Render key, open **IBM operator access**, enter the separate site password, choose IBM hardware, and confirm the run. The site sends the operator password over HTTPS to the backend. The IBM key remains on the server.

## Share feedback

Open a [GitHub issue](https://github.com/PundalikBade/shor-lab-hardware/issues) with the backend, input, and expected and observed results. For classroom feedback, include the worksheet step where students got stuck. Omit API keys from reports.
