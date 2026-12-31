RAILWAY DEPLOYMENT NOTES
=======================

This is a deployment-configuration supplement for the existing
custome-sms GitHub repository. It does NOT include main.py because
the original repository already contains the bot source.

1. Push railway.json, Procfile, requirements.txt, .env.example and
   .gitignore into the root of your existing GitHub repository.
2. In Railway, create a project and deploy from the GitHub repository.
3. In the service Variables tab, set:
   BOT_TOKEN       = a newly generated Telegram bot token
   SMS_USER        = your SMSGate username
   SMS_PASS        = your newly changed SMSGate password
   ALLOWED_IDS     = your Telegram numeric user ID
   SMS_URL         = https://api.sms-gate.app/3rdparty/v1/messages
   SMS_DAILY_LIMIT = 20
   SMS_COOLDOWN_SECONDS = 10
   NUMBER_COOLDOWN_SECONDS = 60
   DB_PATH         = /data/sms_bot.db

4. If you want SQLite data to survive redeploys, add a Railway Volume
   and mount it at /data. Without a persistent volume, local SQLite
   data can be lost when the container is replaced.
5. Ensure only ONE running instance uses this Telegram bot token.
   Stop the old Render service and any local polling process first.
6. Deploy and check Railway logs. The process should start with
   `python main.py`.

SECURITY:
- The repository's previous .env.example exposed real credentials.
  Revoke the old Telegram token and change the SMSGate password.
- Remove secrets from tracked files and Git history where possible.
- Never paste tokens or passwords into chat or commit them to GitHub.

This package provides deployment configuration only. It does not
claim that the bot has been deployed or tested against your accounts.
