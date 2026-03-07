# Home Assistant Driver Integration Test Guide

## Overview

Setup and run integration tests for the HA Driver (`test_home_assistant.py`).  
Tests verify: VOLTTRON Platform → Platform Driver Agent → HA Driver → Home Assistant Server.

## Prerequisites

- Ubuntu VM with VOLTTRON bootstrapped (`bootstrap.py --drivers --force`)
- VM accessible via SSH (port 2222)

## Step 1: Install Home Assistant Core

HA must run in a **separate** venv from VOLTTRON.

```bash
deactivate
cd ~
python3 -m venv ha_env
source ~/ha_env/bin/activate
pip install homeassistant
hass    # first launch takes several minutes
```

Component errors (camera, ffmpeg, cloud) can be safely ignored.

## Step 2: Access HA Web UI

Open a new terminal on your host machine:

```bash
ssh -L 8123:localhost:8123 <username>@127.0.0.1 -p 2222
```

Then open `http://localhost:8123` in your browser and complete initial setup.

## Step 3: Configure HA for Testing

**Create Toggle Helper:**  
Settings → Devices & Services → Helpers → Create Helper → Toggle → Name: **`volttrontest`**

**Generate Long-Lived Access Token:**  
Click username (bottom-left) → Long-Lived Access Tokens → Create Token → copy and save

**Verify connectivity:**

```bash
curl -s -H "Authorization: Bearer <YOUR_TOKEN>" \
  http://127.0.0.1:8123/api/states/input_boolean.volttrontest
```

Expected: JSON with `"state": "off"` or `"state": "on"`.

## Step 4: Run Tests

```bash
cd ~/volttron
source env/bin/activate

export HA_IP=127.0.0.1
export HA_PORT=8123
export HA_ACCESS_TOKEN="<YOUR_TOKEN>"

pytest services/core/PlatformDriverAgent/tests/test_home_assistant.py -v -s
```

## Test Results

9 test instances across 3 platform configurations:

| Configuration | Instance | Result | Explanation |
|--------------|----------|--------|-------------|
| ZMQ + Auth enabled | `volttron_instance0` | **3 PASSED** | Normal config, all tests work |
| RabbitMQ | `volttron_instance1` | **3 SKIPPED** | RabbitMQ not installed |
| ZMQ + Auth disabled | `volttron_instance2` | **3 FAILED** | Platform-level issue — config store fails without auth, causing `KeyError('home_assistant')` |

**The 3 passed tests are the meaningful results.** The 3 failures are a VOLTTRON framework issue, not related to our HA driver code.

### What the 3 passing tests verify

| Test | Action | Verifies |
|------|--------|----------|
| `test_get_point` | Reads toggle state via `get_point` RPC | Driver reads from HA REST API |
| `test_data_poll` | Calls `scrape_all` for all points | HA state ("on"/"off") → integer (1/0) conversion |
| `test_set_point` | Writes state=1, reads back via `scrape_all` | Full write→read roundtrip through entire chain |

## Notes

- **Keep HA running** during tests.
- **Token security**: credentials are read from env variables — never commit tokens to repo.
- **VM Snapshot**: after tests pass, take a VirtualBox snapshot (`ha-tests-passing`).
