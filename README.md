# PhoneBox AI 2.0

A local-first system dashboard inspired by PhonePanal. It shows CPU, memory, GPU and network readings, a resource timeline, a session brief, rule-based smart insights, and a question box for the latest snapshot.

## Open the dashboard

Open [`index.html`](index.html) in a browser. It starts in clearly labeled demo mode with sample data, so the interface works without setup. The **Demo mode** control switches between demo and live-agent attempts.

For live system readings, run the updated PhoneBox desktop agent and open `http://127.0.0.1:8765/ai2`. The dashboard reads PhoneBox's local `/api/state` endpoint. It does not send system data to a cloud AI service.

## About the “AI” features

Smart insights and the question box use local, rule-based analysis of reported metrics. They are not a hosted language model. Missing readings remain unavailable instead of being filled with guessed values. Network figures show throughput, not an internet speed-test result.

## Source and preview

- `index.html` is the standalone dashboard and GitHub repository entry page.
- [`phonebox-main/agent/PhoneBox.Agent/ai2.html`](phonebox-main/agent/PhoneBox.Agent/ai2.html) is the page embedded in the PhoneBox desktop agent.
- [`PhoneBox-AI-2.0-START-HERE.md`](PHONEBOX-AI-2.0-START-HERE.md) has the full setup notes.

The integrated source is based on the MIT-licensed PhoneBox project supplied for this work; see [`phonebox-main/LICENSE`](phonebox-main/LICENSE).
