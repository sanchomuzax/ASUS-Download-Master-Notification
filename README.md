# ASUS Download Master - n8n Integration

This project enables an **ASUS TUF AX3000 V2** router running Download Master to send automated email notifications via **n8n** webhooks whenever a download task is completed.

---

## 1. Prerequisites

* **ASUS Router** with Download Master installed (tested on TUF AX3000 V2).
* **USB Storage** attached to the router to host the scripts.
* **SSH Access** enabled on the router.
* **n8n Instance** accessible from the router's local network.
* **Gmail Account** with OAuth2 credentials configured in n8n.

---

## 2. Router-side Scripts

Due to limitations in the router's BusyBox environment, standard tools like `curl` or `wget` may fail to handle headers or SSL correctly. This implementation uses **netcat (nc)** to send raw HTTP GET requests, ensuring maximum compatibility.

### Production Script: `notify.sh` (v0.08)

This script is triggered automatically by the Download Master service.

* **Location:** `/tmp/mnt/[YOUR_USB_ID]/notify.sh`
* **Function:** It captures the torrent name, sanitizes it, and sends it to the n8n production webhook.

```bash
#!/bin/sh
# notify.sh v0.08 - ASUS TUF AX3000 V2
# n8n call using GET method via nc (netcat)

IP="<YOUR_N8N_SERVER_IP>"
PORT="<YOUR_N8N_PORT>"
WH_PATH="/webhook/<YOUR_WEBHOOK_UUID>"

# Clean filename: remove quotes/slashes, replace spaces with underscores
CLEAN_NAME=$(echo "$TR_TORRENT_NAME" | tr -d '"'\''\\' | tr ' ' '_')

# Send raw HTTP GET request with a 1s delay to capture response
{
    printf "GET $WH_PATH?torrent=$CLEAN_NAME&status=done HTTP/1.1\r\n"
    printf "Host: $IP\r\n"
    printf "Connection: close\r\n"
    printf "\r\n"
    sleep 1
} | nc $IP $PORT > /dev/null 2>&1

```

### Test Script: `notify_test.sh` (v0.09)

Use this script for manual testing with n8n's "Test URL" feature.

* **Location:** `/tmp/mnt/[YOUR_USB_ID]/notify_test.sh`

```bash
#!/bin/sh
# notify_test.sh v0.09
# Triggers the n8n TEST webhook branch

IP="<YOUR_N8N_SERVER_IP>"
PORT="<YOUR_N8N_PORT>"
WH_PATH="/webhook-test/<YOUR_WEBHOOK_UUID>"

CLEAN_NAME="TEST_DATA_$(date +%H%M%S)"

{
    printf "GET $WH_PATH?torrent=$CLEAN_NAME&status=testing HTTP/1.1\r\n"
    printf "Host: $IP\r\n"
    printf "Connection: close\r\n"
    printf "\r\n"
    sleep 1
} | nc $IP $PORT

```

---

## 3. Download Master Configuration

To ensure Download Master executes the script upon completion, modify the `settings.json` file.

1. Locate the config file (usually in the `Download2/config/` directory on your USB drive).
2. Update the following parameters:
* `"script-torrent-done-enabled": true,`
* `"script-torrent-done-filename": "/tmp/mnt/[YOUR_USB_ID]/notify.sh",`


3. Restart the Download Master service or the router to apply changes.

---

## 4. n8n Workflow Configuration

The workflow consists of a Webhook receiver and a Gmail sender node.

### Webhook Node

* **HTTP Method:** `GET`
* **Path:** `download-master-done`
* **Response Mode:** `Immediately`

### Gmail Node

* **Operation:** `Send`
* **Subject:** `Download Master`
* **Message:** `{{ $json.query.torrent.replace(/_/g, ' ') }}`
* **Options -> Append Attribution:** `false` (Disabled to remove the "Sent via n8n" footer)

### Workflow JSON Export

```json
{
  "nodes": [
    {
      "parameters": {
        "path": "download-master-done",
        "options": {}
      },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [0, 0],
      "id": "<NODE_UUID>",
      "name": "Webhook",
      "webhookId": "<WEBHOOK_UUID>"
    },
    {
      "parameters": {
        "sendTo": "<YOUR_EMAIL>@gmail.com",
        "subject": "Download Master",
        "message": "={{ $json.query.torrent.replace(/_/g, ' ') }}",
        "options": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [220, 0],
      "id": "<NODE_UUID>",
      "name": "Send a message",
      "credentials": {
        "gmailOAuth2": {
          "id": "<CREDENTIAL_ID>",
          "name": "Gmail account"
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Send a message", "type": "main", "index": 0 }]]
    }
  }
}

```

---

## 5. Troubleshooting & Technical Notes

* **Variable Collision:** Avoid using the reserved system variable `$PATH` in your scripts. Overwriting it will prevent the shell from finding basic commands like `tr` or `printf`. This implementation uses `WH_PATH`.
* **Line Endings:** HTTP headers must end with `\r\n` (CRLF). Using `printf` ensures that these characters are correctly sent to the n8n server.
* **GET vs POST:** While POST is traditional for data, GET requests are more robust in restricted environments as they bypass `Content-Length` calculations and complex JSON escaping issues.
* **File Permissions:** Ensure the scripts are executable by running `chmod +x /path/to/script.sh`.
* **Path Persistence:** Verify the USB mount path (e.g., `/tmp/mnt/USB1TB`) as it may change if multiple drives are reconnected.
