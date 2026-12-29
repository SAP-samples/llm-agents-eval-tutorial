# Evaluation Logs

Full Inspect AI `.eval` trace archives are intentionally **not** committed to this public repository (and are excluded via `.gitignore`). Evaluation logs are stored unencrypted and contain full prompt histories, tool outputs, and model responses, which can inadvertently expose sensitive data or internal paths if published.

## Generating Logs Locally

Run the cells in `agent_eval_react_purchase_order.ipynb` to generate fresh evaluation logs locally in the gitignored `logs/` directory.

## Viewing Logs Safely

`inspect view` serves evaluation traces **without authentication**. Always bind it exclusively to the local loopback interface (`127.0.0.1`) and never expose port `7575` on `0.0.0.0` or a shared/public network:

```bash
inspect view --host 127.0.0.1 --port 7575
```

- Open `http://127.0.0.1:7575` in your local browser.
- Restrict filesystem permissions on your local `logs/` directory (for example, `chmod 700 logs` on macOS/Linux) and delete logs when no longer needed.
- If remote viewing is required in a shared environment, place `inspect view` behind an authenticated reverse proxy or an SSH local port-forward (`ssh -L 7575:127.0.0.1:7575 <host>`).
