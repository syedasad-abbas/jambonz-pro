# jambonz Mini Call Flow with External Provider Switch

## Topology Snapshot
- **VM1 (192.168.1.23)** – RKE2 server node + jambonz Helm release (feature-server, sbc-inbound/outbound, drachtio, redis, mysql, rtpengine, etc.).
- **VM2 (192.168.1.25) & VM3 (192.168.1.26)** – RKE2 agent nodes. Pods can land on any worker; check `kubectl get pods -o wide`.
- **VM4** – Provider switch (docker-compose) registered by Zoiper clients and peered (static trunk) with jambonz SBC.
- **Provider → jambonz SIP ingress** – `sbc-inbound` NodePort `32050/tcp` on whichever node hosts the pod.
- **jambonz → Provider SIP egress** – `sbc-outbound` uses the `sip_gateways` DB record to reach VM4.
- **Media** – `rtpengine` pods (cluster IP) allocate RTP ports; packets hairpin through node IPs or provider IP depending on ICE/SIP topology.

---

## Inbound Call Flow (Provider → jambonz → Application → Zoiper)
1. **Provider switch sends INVITE** to `192.168.1.x:32050` (NodePort of `sbc-inbound`).
2. `sbc-inbound` terminates SIP TLS/TCP/UDP, normalises headers, and queries MySQL/Redis for routing:
   - Resolves the inbound `call_routes` rule (URI, DID, trunk) for the default account.
   - Fetches JWT/Encryption secrets from the `jambonz-secret` Kubernetes secret.
3. `sbc-inbound` hands signalling to **drachtio** (`drachtio.<ns>.svc:9022`) which maintains the SIP dialog and relays events to **feature-server** via an internal SIP client.
4. **feature-server** evaluates the matched application (`application_sid`) and executes the call hook (HTTP/JSON) if defined. Typical flow:
   - Fire REST hook or run built-in verb list (“dial time” application in your DB).
   - Allocate call leg in Redis/MySQL, authenticate against account/API keys.
5. If the application dials an endpoint (Zoiper extension 1001), feature-server:
   - Creates a B-leg via drachtio to the target SIP URI (through `sbc-outbound` or drachtio local gateway).
   - Requests media allocation from **rtpengine** to anchor RTP (advertises node IP/subnet defined in `values.yaml`).
6. **Zoiper** on VM4 receives ringing; upon answer, RTP flows:
   - Provider/Zoiper ↔ rtpengine sidecar ↔ FreeSWITCH sidecar (if used) ↔ target leg.
7. CDRs and call state are persisted in MySQL; metrics go to Influx if enabled.

### Key Requirements
- NodePort 32050 reachable from provider/Zoiper.
- `sip_gateways` table contains provider auth/host for inbound legs.
- Application (`application_sid`) targets Zoiper extension 1001 or desired SIP URI.
- `featureServer.hostNetwork=true` (Helm) exposes REST API/SIP ports on node IP so external tools can reach them without port-forward.

---

## Outbound Call Flow (Zoiper/App → jambonz → Provider)
There are two initiation modes:

### 1. REST-Initiated Outbound (Programmatic)
1. External script hits feature-server REST:
   ```
   POST http://<feature-node-ip>:3000/v1/Accounts/<acct_sid>/Calls
   Auth: Basic (<acct_sid>:<api_access_key>)
   Body: { "from": "<caller>", "to": "1001", "application_sid": "4ca2fb6a-..." }
   ```
2. feature-server validates auth, loads application, and creates outbound leg via `sbc-outbound`.
3. `sbc-outbound` selects the provider gateway (from `sip_gateways`) and sends INVITE to VM4.
4. Provider switch routes the call to Zoiper extension 1001; RTP again flows through rtpengine.
5. If the application collects digits or bridges to PSTN, feature-server manages B-leg creation and teardown.

### 2. SIP-Initiated Outbound (Zoiper REGISTERs to jambonz)
1. Zoiper registers to `sbc-registrar` (NodePort or hostNetwork) using credentials seeded in MySQL.
2. User dials a PSTN number; `sbc-outbound` receives INVITE, matches outbound route, and forwards to provider gateway.
3. feature-server and rtpengine service the call as above.

---

## Configuration Checklist
- **Node Exposure**
  - `featureServer.hostNetwork=true` (done) → REST/SIP accessible on node IP where the pod runs.
  - Ensure `sbc-inbound` NodePort (32050) and any additional NodePorts (e.g. RTP) are allowed through host firewalls.
- **Database Seeds**
  - `accounts`, `api_keys`, `applications`, `call_routes`, `sip_gateways`, and optional `phone_numbers` must contain entries for your provider and users.
- **FreeSWITCH Sidecar**
  - Stays inside the pod; not the same as your provider FreeSWITCH. It handles media resources for jambonz apps (TTS, conference, etc.).
- **Provider Switch**
  - Configure static trunk pointing to jambonz NodePort with `register=no` (or matching credentials if you require registration).
  - Allow RTP towards the node CIDR (`featureServer.subnet`, default `10.42.0.0/16`) and back to Zoiper.

---

## Troubleshooting Tips
- `kubectl logs -n jambonz deploy/feature-server` → application logic, REST errors, expression-eval failures.
- `kubectl logs -n jambonz deploy/sbc-inbound` → inbound SIP, routing decisions.
- `kubectl logs -n jambonz deploy/sbc-outbound` → outbound SIP, gateway auth.
- `kubectl logs -n jambonz deploy/rtpengine` → media allocation, network issues.
- Verify feature-server node placement whenever you change host networking: `kubectl get pods -n jambonz -o wide | grep feature-server`.
- Use `sngrep` on VM4 to watch provider-side SIP to ensure invites hit and responses return.

