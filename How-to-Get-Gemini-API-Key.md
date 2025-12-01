# How to get Gemini API Key

### To get a Gemini API key:

1. Sign in to Google Cloud Console: https://console.cloud.google.com/
2. Create or select a project: use the project dropdown → New Project (or choose an existing project).
3. Enable the Gemini API: Console → APIs & Services → Library → search for "Gemini API" and click Enable.

<img src="https://github.com/user-attachments/assets/13480e77-8050-4c4d-a868-0b3591a5de9f" width="600" />

<br/><br/>

<img src="https://github.com/user-attachments/assets/25d69463-9ac4-4794-b750-f47c53f781fb" width="600" />
<br/>


4. Create an API key: Console → APIs & Services → Credentials → Create Credentials → API key.

<img width="542" height="308" src="https://github.com/user-attachments/assets/552472e0-15bb-4681-8b11-ddf4fec47c2a" />

<br/><br/>

<img src="https://github.com/user-attachments/assets/2297464a-9ef1-4c7d-8ec2-8d40f2c0a35b" width="600" />

<br/><br/>

<img src="https://github.com/user-attachments/assets/c59fa25e-99e8-496d-9a5e-fc70d7839d51" width="600" />
<br/>

5. Secure the key (optional):
  - Restrict the key to the Gemini API (Generative Language API) via API restrictions.
  - Store keys in environment variables or a secure secret manager; do not commit them to source control.

6. Test and rotate:
  - Follow the Gemini API documentation for request examples and where to include the key.
  - Regularly rotate keys and revoke unused keys.

### Note — Billing and quotas

- Google Cloud APIs are paid services; enable billing for the project to avoid interruptions.
- New users may receive a free trial credit (check the console for current offers and terms).
- Configure budgets, alerts, and quota monitoring in Billing → Budgets & alerts to avoid unexpected charges.
- Review quota limits for the Gemini API and request increases if needed.

For exact request formats and SDK examples, see the official Google Cloud / Gemini API documentation in the Cloud Console.