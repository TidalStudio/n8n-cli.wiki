
Common issues and their solutions.

## Connection Refused

**Error:** `Connection error: Cannot connect to n8n instance`

**Causes:**
- n8n is not running
- Wrong URL in configuration
- Firewall blocking connection

**Solutions:**
1. Verify n8n is running: `curl http://localhost:5678/healthz`
2. Check configured URL: `cat ~/.config/n8n-cli/.env`
3. Reconfigure: `n8n-cli configure`

---

## 401 Unauthorized

**Error:** `Authentication failed: Invalid or expired API key`

**Causes:**
- Invalid API key
- API key expired or revoked

**Solutions:**
1. Generate a new API key in n8n Settings > API
2. Reconfigure: `n8n-cli configure`

---

## 404 Not Found

**Error:** `Not found: Workflow not found: 123`

**Causes:**
- Workflow/execution ID doesn't exist
- Workflow was deleted

**Solutions:**
1. List available workflows: `n8n-cli workflows`
2. Verify the ID is correct

---

## Timeout Error

**Error:** `Timeout: Execution did not complete within 300s`

**Causes:**
- Workflow takes longer than timeout
- n8n instance is slow or overloaded

**Solutions:**
1. Increase timeout: `n8n-cli trigger 123 --wait --timeout 600`
2. Use async mode without `--wait` and poll manually

---

## Configuration Not Found

**Error:** `Configuration required. Run 'n8n-cli configure' first.`

**Causes:**
- First time using the CLI
- Config file was deleted

**Solutions:**
1. Run initial setup: `n8n-cli configure`
2. Or set environment variables:
   ```bash
   export N8N_API_URL=http://localhost:5678
   export N8N_API_KEY=your-api-key
   ```

---

## Invalid JSON

**Error:** `Invalid JSON - Expecting property name at line 1, column 2`

**Causes:**
- Malformed JSON in `--data` flag
- Invalid JSON file

**Solutions:**
1. Validate JSON: `echo '{"key": "value"}' | jq .`
2. Check for common issues: missing quotes, trailing commas

---

## SSL Certificate Errors

**Error:** `SSL: CERTIFICATE_VERIFY_FAILED`

**Causes:**
- Self-signed certificate on n8n instance
- Expired SSL certificate

**Solutions:**
1. Use HTTP instead of HTTPS for local development
2. Update your n8n SSL certificate
3. (Not recommended) Set `SSL_CERT_FILE` environment variable

---

## Permission Denied (Config File)

**Error:** `Permission denied: ~/.config/n8n-cli/.env`

**Causes:**
- Config file has wrong permissions
- Config directory owned by different user

**Solutions:**
1. Fix permissions: `chmod 600 ~/.config/n8n-cli/.env`
2. Fix ownership: `chown $USER ~/.config/n8n-cli/.env`
